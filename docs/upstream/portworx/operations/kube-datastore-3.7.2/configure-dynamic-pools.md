# Enable KDS Dynamic Pools on a Portworx Cluster

Source: https://docs.portworx.com/portworx-enterprise/operations/kube-datastore-3.7.2/configure-dynamic-pools (Portworx Enterprise latest)

Enable KDS Dynamic Pools on a Portworx Cluster | Portworx Enterprise Documentation

This topic explains how to enable Kube Datastore (KDS) dynamic pools based on your cluster configuration.

## Prerequisites​

Before enabling dynamic pools, ensure that your cluster meets the following requirements:

- Portworx Enterprise 3.7.2 or later is installed.

- Portworx Operator 26.5.0 or later is installed.

- Stork 26.5.0 or later is installed.

- The cluster uses FlashArray Cloud Drives (FACD) as the storage backend.

- The cluster uses PX-StoreV2.

- The cluster runs on a supported platform.

- The cluster does not use an auto journal device. Verify that `spec.cloudStorage.journalDeviceSpec` is not set to `auto` and that `-j auto` is not configured in `spec.commonConfig.args`, the `portworx.io/misc-args` annotation, or any node-level overrides in `spec.nodes[].cloudStorage.journalDeviceSpec` of the `StorageCluster` resource.

- If you plan to use PX-Fast volumes on dynamic pools, ensure that all nodes run PX fuse kernel driver version 3.7.2 or later. For remote fastpath, review the remote fastpath prerequisites.

- TCP port `17024` is open between Portworx nodes for fast node-down detection. Ensure that network policies, host firewalls, security groups, and other network controls allow communication over this port.

- Pools intended for dynamic pool failover do not contain SharedV4 volumes, volumes with journal profiles, or volumes with a replication factor greater than 1 (`repl>1`).

### Additional requirements for existing clusters​

Before enabling dynamic pools for the first time on an existing cluster or upgrading a cluster that uses dynamic pools under Directed Availability (DA) to the generally available (GA) version:

- Verify that the KubeVirt live migration settings, including `bandwidthPerMigration` and `completionTimeoutPerGiB`, are configured for your VM workloads. Incorrect settings can delay or prevent VM live migrations and potentially block Portworx Enterprise or OpenShift Container Platform (OCP) upgrades. For more information, see the Red Hat documentation on VM live migration settings.

- Allow enough time for the upgrade based on the cluster configuration and the number of pools to relocate. When dynamic pools are enabled, the Portworx Operator relocates dynamic pools from each node before restarting Portworx. Because pools move sequentially, clusters with more pools can take longer to upgrade.

warning

Portworx does not failover pools that contain any of the following volumes:

- Volumes with `repl=2` or higher

- SharedV4 volumes

- Volumes with journal profiles

- PX-Fast volumes, unless all nodes run PX fuse kernel driver version 3.7.2 or later

If a pool contains any of these volumes, the entire pool remains ineligible for failover, even if it also contains `repl=1` volumes. When Portworx restarts on the node hosting the pool, the volumes in that pool can become temporarily unavailable. Therefore, before upgrading:

- Change the replication factor of existing volumes with `repl=2` or higher to `repl=1`, including OpenShift Virtualization golden images (boot sources) in the `openshift-virtualization-os-images` namespace.

- Ensure that no SharedV4 volumes or volumes with journal profiles remain on pools intended for relocation.

- Disable fastpath on each fastpath volume before upgrading:

```

pxctl host attach --fastpath=false <volume-id>

```

 To re-enable fastpath after the upgrade, contact Portworx Support to upgrade the PX-Fuse kernel driver to version 3.7.2 or later. After the driver is upgraded, enable fastpath on the volumes. For more information, see PX-Fast volumes.

Also, verify that `px-rwx-block-kubevirt-repl1` is configured as the default KubeVirt `StorageClass` for newly created volumes. Changing the default `StorageClass` does not affect existing volumes or make their pools eligible for relocation. For more information, see Create a StorageClass.

To check pool eligibility before upgrading, run:

```

pxctl cluster provision-status

```

Review the `DYNAMIC` column:

- `yes`: The pool is dynamic and eligible for relocation, provided no other conditions prevent the operation.

- `no`: The pool is static and is not eligible for dynamic pool relocation.

## Choose the Appropriate Procedure​

Choose the procedure that matches your environment:

ScenarioDescriptionProcedure

New Portworx clusterEnable dynamic pools during a new Portworx Enterprise installation.Enable dynamic pools on a new Portworx cluster

Existing Portworx cluster without dynamic poolsUpgrade your existing Portworx cluster and enable dynamic pools for the first time. This workflow requires preparing existing volumes using the migration tool. Contact Portworx Support to obtain the tool.Enable dynamic pools on an existing Portworx cluster

Existing Portworx cluster with dynamic poolsUpgrade your existing Portworx cluster with dynamic pools already enabled.Upgrade a cluster with dynamic pools

VMware migrationMigrate VMware VMs to OpenShift Virtualization on Kube Datastore.Migrate VMs from VMware to Kube Datastore

## Enable dynamic pools on a new Portworx cluster​

To enable dynamic pools during a new Portworx Enterprise installation, follow the FlashArray installation procedure and enable dynamic pools when generating the Portworx specification.

-
Prepare your environment for installing Portworx with FlashArray.

-
Sign in to Portworx Central and generate the Portworx specification:

- In the Generate Portworx Specification section, select OpenShift 4+ as the distribution and click Customize.

- On the Storage tab:

- Select PX-Store V2 as the datastore type.

- Select Enable Dynamic Pools.

For more information, see Generate Portworx Specification.

The generated specification includes the following fields:

```

spec:

  kubeDatastore:

    enableDynamicPools: true

  cloudStorage:

    provider: pure

```

The `enableDynamicPools` field enables dynamic pools, and `cloudStorage.provider` specifies Pure Storage as the cloud storage provider.

note

- Reserve enough pool slots on each node to accommodate pools relocated during failover. Set `limit_pools_count` to four more than the number of pools you plan to create per node. The maximum value is 16, and the default is 8. For more information, see Plan pool capacity for failover.

- If call home is enabled but telemetry is disabled, the Portworx Operator automatically enables telemetry and restarts the Portworx pods. To avoid this automatic change, explicitly set `spec.monitoring.telemetry.enabled` to `true` in the `StorageCluster` specification. For more information, see Portworx Telemetry.

-
(Optional) If your environment has multiple FlashArrays, choose which FlashArray backs each storage pool. For more information, see Provision storage pools from a specific FlashArray.

-
(Optional) If you use Secure Multi-Tenancy (SMT), you can place Portworx system volumes in specific FlashArray pods. For more information, see Customize Portworx system volumes for secure multi-tenancy.

-
Complete the installation by applying the specification. For more information, see Apply Portworx Specification.

-
Verify that `px-rwx-block-kubevirt-repl1` is the default KubeVirt `StorageClass`.

note

If OpenShift Virtualization is already enabled when you install Portworx with dynamic pools enabled, the Portworx Operator configures `px-rwx-block-kubevirt-repl1` as the default KubeVirt `StorageClass` by adding the `storageclass.kubevirt.io/is-default-virt-class: "true"` annotation.

If you enable OpenShift Virtualization after installing Portworx, manually configure `px-rwx-block-kubevirt-repl1` as the default KubeVirt `StorageClass`. Remove the default annotation from `px-rwx-block-kubevirt` and add it to `px-rwx-block-kubevirt-repl1`:

```

oc annotate sc px-rwx-block-kubevirt storageclass.kubevirt.io/is-default-virt-class-

oc annotate sc px-rwx-block-kubevirt-repl1 storageclass.kubevirt.io/is-default-virt-class=true --overwrite

```

For more information, see Create a StorageClass.

-
Verify that dynamic pools are enabled:

-
Check the `StorageCluster` configuration:

```

kubectl get stc -n portworx <storage-cluster-name> -o jsonpath='{.spec.kubeDatastore}'

```

Replace `<storage-cluster-name>` with the name of your `StorageCluster`.

Verify that the output includes:

```

{"enableDynamicPools":true}

```

-
Check the `StorageCluster` status:

```

kubectl get stc <storage-cluster-name> -n portworx

```

Wait until the `STATUS` field displays `Running`. The status might display `Updating` while Portworx applies the configuration.

note

When you enable dynamic pools, Portworx adds a metadata drive to all non-storageless nodes. This drive supports dynamic pool operations and remains attached to its node during pool relocation.

## Enable dynamic pools on an existing Portworx cluster​

Use this procedure to enable dynamic pools on an existing Portworx Enterprise cluster that does not currently use dynamic pools.

The procedure involves the following steps:

- Upgrade Portworx Enterprise and enable dynamic pools.

- Use the migration tool to identify conditions that prevent pool failover and prepare existing volumes. Contact Portworx Support to obtain the tool.

- Use the pool descheduler to assign pools to affinity groups. Rebalance then moves pools according to these assignments.

### Verify cluster eligibility​

Before upgrading, verify that the cluster meets the following requirements:

RequirementWhy it mattersAction

The cluster uses PX-StoreV2.Dynamic pools require PX-StoreV2.If the cluster uses PX-StoreV1, migrate to PX-StoreV2. See Migrate from PX-StoreV1 to PX-StoreV2.

The cluster uses FlashArray Cloud Drives.Dynamic pools require FACD storage.Dynamic pools cannot be enabled on other storage backends.

Each pool contains one drive.Dynamic pools require one FACD per pool.Existing multi-drive pools cannot be converted to dynamic pools.

All pools and volumes are healthy.Unhealthy or full pools can prevent migration.Resolve health and capacity issues before continuing.

Pools intended to become dynamic do not contain SharedV4 volumes, volumes with `repl=2` or higher, or volumes with journal profiles.These volume types prevent pools from becoming dynamic.Use replica affinity rules to place these volumes in static pools so that the remaining pools meet dynamic pool requirements.

The cluster does not use an auto journal device.Dynamic pools do not support node journal devices configured with `journalDeviceSpec: auto` or `-j auto`. Portworx does not support removing an existing node journal device in place.Verify that `spec.cloudStorage.journalDeviceSpec` is not set to `auto` and that `-j auto` is not configured in the `StorageCluster` arguments or node-level overrides. Do not enable dynamic pools if the cluster uses an auto journal device.

All disks belonging to a VM use the same replication factor.Mixed replication factors prevent the required VM volume placement during conversion.Configure the same replication factor for all disks belonging to the VM.

Volumes intended for dynamic pools use `repl=1`.Dynamic pools require volumes with replication factor 1 (`repl=1`).Use replica affinity rules to place volumes with `repl=2` or higher in static pools.

Resolve any conditions that prevent dynamic pool failover before continuing.

### Upgrade Portworx Enterprise and enable dynamic pools​

-
Upgrade Portworx Operator.

For more information, see Upgrade Portworx Operator.

-
Upgrade Portworx Enterprise.

For more information, see Upgrade Portworx Clusters using the Operator.

-
Enable dynamic pools in the `StorageCluster` resource by adding the following fields:

```

spec:

  kubeDatastore:

    enableDynamicPools: true

  cloudStorage:

    provider: pure

```

important

You can enable dynamic pools during a Portworx Enterprise upgrade only if the cluster is already running version 3.5.0 or later.

-
Portworx Enterprise 3.5.0 or later: Apply the dynamic pool configuration along with the version update to Portworx Enterprise 3.7.2 or later to enable dynamic pools during the upgrade.

-
Versions earlier than 3.5.0: Complete the upgrade to Portworx Enterprise 3.7.2 or later before enabling dynamic pools.

Reserve enough pool slots on each node for failover. Set `limit_pools_count` to four more than the planned number of pools per node. The maximum value is `16`, and the default is `8`. For more information, see Plan pool capacity for failover.

-
Verify that dynamic pools are enabled:

-
Check the `StorageCluster` configuration:

```

kubectl get stc -n portworx <storage-cluster-name> -o jsonpath='{.spec.kubeDatastore}'

```

Replace `<storage-cluster-name>` with the name of your `StorageCluster`.

Verify that the output includes:

```

{"enableDynamicPools":true}

```

-
Check the `StorageCluster` status:

```

kubectl get stc <storage-cluster-name> -n portworx

```

Wait until the `STATUS` field displays `Running`. The status might display `Updating` while Portworx applies the configuration.

-
Prepare existing volumes using the migration tool.

The migration tool identifies conditions that prevent pool failover and prepares eligible volumes by handling replica reduction and volume colocation. Do not perform these operations manually because they can cause placement issues.

To obtain and run the supported migration tool, contact Portworx Support.

-
Verify that `px-rwx-block-kubevirt-repl1` is the default KubeVirt `StorageClass`.

If it is not the default, remove the `storageclass.kubevirt.io/is-default-virt-class: "true"` annotation from the current default `StorageClass` and add it to `px-rwx-block-kubevirt-repl1`.

For more information, see Create a StorageClass.

-
(Optional) Generate a pool affinity group placement plan to optimize pool distribution after converting volumes from `repl=2` to `repl=1`:

```

pxctl service pool affinity-group plan

```

-
Review and apply the placement plan:

```

pxctl service pool affinity-group plan --apply

```

For more information, see Dynamic pool descheduler.

-
Wait for rebalance to complete.

Rebalance moves pools according to their affinity group assignments. For more information, see Dynamic pool rebalance.

## Upgrade a cluster with dynamic pools​

Use this procedure to upgrade a cluster running Portworx Enterprise with dynamic pools enabled. The existing dynamic pool configuration is retained during the upgrade.

Volumes that use dynamic pool failover already use `repl=1`, and existing KubeVirt volumes use pool-level topology.

After upgrading, reboot every node to load the GA kernel module.

Use the pool descheduler to establish affinity group assignments and rebalance the existing pools.

### Upgrade Portworx Enterprise​

-
Upgrade Portworx Operator.

For more information, see Upgrade Portworx Operator.

-
Upgrade Portworx Enterprise.

For more information, see Upgrade Portworx Clusters using the Operator.

warning

With Portworx Operator 26.5.0, upgrading Portworx Enterprise version from 3.6.0 or later to 3.7.2 or later does not relocate dynamic pools before restarting Portworx on each node. As a result, VMs using `repl=1` volumes can experience I/O interruptions while Portworx restarts on nodes hosting their storage.

Schedule the upgrade during a maintenance window.

To skip pool relocation during the upgrade, see Disable pool relocation during upgrades.

-
After the `StorageCluster` upgrade completes, reboot each node, one at a time, to load the GA kernel module.

warning

Rebooting every node is required after every DA to GA upgrade, whether or not the cluster uses fastpath volumes.

A rolling upgrade does not replace the loaded Portworx kernel module. Until you reboot a node, it continues using the DA kernel module, which lacks GA features such as fast failover for fastpath pools. Skipping the reboot can cause fastpath pool migrations to fail and retry indefinitely. The `StorageCluster` can remain in the `UpdatePaused` phase, and Portworx does not raise an alert indicating that a reboot is required.

For each node:

-
(Optional) To reduce the impact on `repl=1` volumes, pause rebalance and migrate the node's pools before rebooting.

Pause rebalance once, before the first node:

```

pxctl cluster options update --pause-dynamic-pool-rebalance=true

```

Migrate the pools from the node:

```

pxctl service pool migrate --node <node-id>

```

Wait until the migration completes. To check the status, run:

```

pxctl service pool migrate status --source-node-id <node-id>

```

For more information, see Controlled failover.

-
Reboot the node.

-
Wait until the node reports `Ready`, and uncordon it if it is cordoned.

-
Verify that Portworx reports `Online` on the node and that `/sys/module/px/srcversion` matches the `srcversion` of the kernel module shipped with the new Portworx Enterprise version.

-
Wait for Portworx to report `Online` before rebooting the next node.

If you paused rebalance, resume it after rebooting the last node:

```

pxctl cluster options update --pause-dynamic-pool-rebalance=false

```

-
Generate a pool affinity group placement plan by running the pool descheduler:

```

pxctl service pool affinity-group plan

```

For more information, see Dynamic pool descheduler.

note

You can also create affinity groups and assign pools manually instead of using a placement plan. For more information, see Pool affinity groups.

-
Review and apply the placement plan:

```

pxctl service pool affinity-group plan --apply

```

-
Wait for rebalance to complete.

Rebalance moves pools according to the updated affinity group assignments.

-
Verify pool placement and VM hyperconvergence:

```

pxctl service pool affinity-group --group-by node

```

Verify that `SPLIT` is `no` for affinity groups that should remain together.

## Migrate VMs from VMware to Kube Datastore​

You can migrate existing VMs from VMware to OpenShift Virtualization on Kube Datastore using Rapid VM Migration. Rapid VM Migration uses the Migration Toolkit for Virtualization with `XCOPY` to offload data copying to FlashArray.

For the complete procedure, see Rapid Migration of VMs from VMware to OpenShift Virtualization using XCOPY.

Rapid VM Migration also supports initial hyperconvergence. For more information, see Use a WaitForFirstConsumer StorageClass for hyperconvergence.

In this topic:
