# Kube Datastore for Portworx Enterprise 3.7.0

Source: https://docs.portworx.com/portworx-enterprise/operations/kube-datastore-3.7.0 (Portworx Enterprise latest)

Kube Datastore for Portworx Enterprise 3.7.0 | Portworx Enterprise Documentation

important

Kube Datastore (KDS) was available under Directed Availability (DA) in Portworx Enterprise 3.7.0 and is now generally available (GA) in version 3.7.2. Upgrade to Portworx Enterprise 3.7.2 to access additional capabilities, including higher scale limits, compute-aware placement and hyperconvergence, and fastpath support on KDS dynamic pools. For more information, see Kube Datastore for Portworx Enterprise 3.7.2 and Dynamic Pool Failover.

Kube Datastore (KDS) is a logical grouping of Portworx storage pools backed by the same FlashArray. KDS consists of one or more static or dynamic pools attached to different Kubernetes worker nodes. In a FlashArray Cloud Drive (FACD) deployment, Portworx creates one KDS for each FlashArray used by the cluster.
For example, if a cluster uses two FlashArrays, Portworx creates two Kube Datastores and each KDS contains the storage pools backed by its corresponding FlashArray.

With KDS, you can:

- View storage capacity at the FlashArray level.

- Place volumes on storage pools backed by a specific FlashArray.

- Manage storage pools across multiple Kubernetes nodes.

- Use dynamic pools to provide availability for `repl=1` volumes during node failures or maintenance.

Portworx applies the following labels to storage pools associated with a KDS:

LabelValueDescription

`kube_datastore`FlashArray nameIdentifies the KDS that contains the pool. Portworx uses this value as the KDS display name.

`kube_datastore_id`FlashArray UUIDUniquely identifies the KDS. Portworx uses this value in volume placement rules.

Portworx manages these labels automatically. You cannot manually add, modify, or remove them.

## Static and dynamic storage pools in KDS​

Portworx defines static and dynamic pools as follows:

Static pools: Static pools are storage pools that cannot move between nodes during pool failover. These pools contain volumes with `repl=2` or higher. If a node fails, another replica on a healthy node can continue serving replicated volumes. These pools can containSharedV4 volumes, or volumes with journal profiles.

Dynamic pools: Dynamic pools are storage pools that can move between nodes during failover. These pools contain volumes with replication factor 1 (`repl=1`). They use FlashArray Cloud Drives (FACD) and rely on FlashArray for storage redundancy. If a node fails, Portworx moves the pool and its volumes to a healthy node. The data remains on FlashArray, so Portworx does not need to copy data or rebuild replicas.

A KDS can contain both, dynamic pools with `repl=1` volumes and static pools with `repl=2` volumes. If a node fails, only the dynamic pools move.

For more information about failover behavior, destination-node selection, and conditions that prevent failover, see Dynamic Pool Failover.

### When to use static vs dynamic pools​

Choose the pool type based on your workload's storage and availability requirements.

-
Use dynamic pools for KubeVirt VMs, container workloads, and other applications that use `repl=1` volumes on FlashArray. Choose dynamic pools if you want Portworx to move pools and their volumes to healthy nodes during failover without copying data or rebuilding replicas. Dynamic pools rely on FlashArray for storage redundancy, reducing storage consumption, network traffic, and processing overhead associated with Portworx replication.

-
Use static pools for workloads that require repl=2 or higher for data availability, or when you use SharedV4 volumes or volumes with journal profiles. Pools backed by local or pre-provisioned storage also remain static.

To control volume placement, use volume placement strategies.

## Why use KDS dynamic pools?​

In a traditional shared-nothing environment, each Kubernetes worker node has its own storage. Portworx replicates volumes across nodes to protect data. For example, a volume with `repl=3` has three replicas on different nodes.

However, when multiple storage pools use the same FlashArray, Portworx replication adds overhead because FlashArray already provides storage-level redundancy. This overhead includes:

- Storage capacity: Multiple replicas consume additional capacity on the same FlashArray.

- Network traffic: Portworx sends replicated writes between worker nodes.

- Storage processing: FlashArray processes the additional data created by Portworx replication.

KDS dynamic pools reduce this overhead by using volumes with replication factor 1 (`repl=1`). These volumes rely on FlashArray for data protection, while Portworx provides availability by moving dynamic pools between nodes instead of maintaining additional replicas.

Dynamic pools provide the following benefits:

- Reduced storage consumption: Volumes use one Portworx replica instead of multiple replicas.

- Reduced network traffic: Portworx does not generate replication or replica rebuild traffic between nodes for `repl=1` volumes.

- Reduced storage processing: FlashArray does not process the additional copies created by Portworx replication.

- Pool failover without copying data: Portworx moves the pool and its volumes to another node without copying data or rebuilding replicas.

- Flexible pool placement: Portworx can move pools between healthy nodes that meet the placement and capacity requirements.

- VM storage placement: Portworx can keep related KubeVirt VM storage pools together on the same node to improve I/O performance.

## Storage configuration for dynamic and static Pools​

Dynamic pool failover requires volumes with a replication factor of 1 (`repl=1`). However, Portworx allows volumes with higher replication factors (`repl=2` or `repl=3`) to be provisioned even when dynamic pools are enabled, without reporting an error. These volumes rely on Portworx replication for high availability.

Clusters with a mix of static and dynamic pools are supported, but require careful planning to ensure proper workload placement and expected failover behavior.

When you configure storage, follow these guidelines:

- Use dynamic pools for workloads that require fast failover using shared storage backends.

- Use static pools for workloads that require replication-based availability (`repl=2+`).

- Configure storage classes with the appropriate replication factor. For example,`repl=1` for dynamic pools.

If you are migrating from a replication-based setup to dynamic pools:

- Convert existing volumes to `repl=1` using HA reduction. For more information, see Decreasing the replication factor.

- Pool failover does not occur if any volume in the pool has a replication factor greater than 1.

In mixed environments:

- Pools with `repl=1` volumes can fail over across nodes.

- Pools with `repl=2+` volumes use replication-based recovery.

- Failover eligibility is determined at the pool level based on the volumes present.

## Create a Kube Datastore on a specific FlashArray​

Portworx Enterprise creates a Kube Datastore when the first storage pool is provisioned on a FlashArray. To control which FlashArray Portworx uses for a storage pool, specify the `storage_backend` field in the device specification. Set the value to the FlashArray name or management endpoint.

### Create pools from multiple FlashArrays during installation​

To provision a separate storage pool from each FlashArray on every storage node, add a device specification for each FlashArray to the `cloudStorage` section of the `StorageCluster`:

```

spec:

  cloudStorage:

    deviceSpecs:

      - size=100,storage_backend=<fa1-name>

      - size=100,storage_backend=<fa2-management-endpoint>

      - size=200,storage_backend=<fa3-name>

```

This configuration provisions three separate storage pools on each storage node, one from each FlashArray. Portworx creates a separate Kube Datastore for each FlashArray when its first pool is provisioned.

Pool provisioning honors CSI topology. If a device specification includes the `pod` field, Portworx also honors the specified FlashArray pod placement.

note

Portworx Enterprise applies `deviceSpecs` only when provisioning a new storage node. Changes to `deviceSpecs` do not affect existing storage nodes. Similarly, changes that you make to storage pools on an existing node by using `pxctl` are not reflected in the `StorageCluster` specification.

### Create a pool on a FlashArray added to an existing cluster​

To create a storage pool on a FlashArray that you added to an existing Portworx cluster, run the following command on each storage node where you want to create the pool:

```

pxctl service drive add --newpool --spec size=<size>,storage_backend=<fa-name>

```

Replace:

- `<size>` with the pool size.

- `<fa-name>` with the name of the FlashArray.

Portworx Enterprise creates a Kube Datastore for the FlashArray when the first storage pool is provisioned on it. Additional pools provisioned on the same FlashArray are automatically associated with the existing Kube Datastore.

## List Kube Datastores​

To list the Kube Datastores in your Portworx cluster, run the following command:

```

pxctl kubedatastore list

```

You can also use the `kds` alias:

```

pxctl kds list

```

Example output:

```

NAME            SIZE            AVAILABLE       USED    PROVISIONED     NUMBER OF POOLS

ph530-a25       882 GiB         838 GiB         44 GiB  0 B             6

```

For more information, see pxctl kubedatastore.

note

The `AVAILABLE` value represents the total available capacity across all pools in the KDS. Because this capacity is distributed across multiple pools, the maximum size of an individual volume can be smaller than the reported `AVAILABLE` value.

## Limitations​

Consider the following when you use Kube Datastore:

- Kube Datastore supports only the FlashArray CloudDrive (FACD) backend.

- Portworx Enterprise creates a KDS for a new FlashArray only after at least one storage pool is created on that FlashArray.

- A pool associated with a KDS cannot include drives from another FlashArray.

- The `pxctl kds list` command reports only the current KDS capacity. To monitor historical KDS capacity and performance trends, use the Kube Datastore metrics.

## Related topics​

- Dynamic Pool Failover for Portworx Enterprise 3.7.0

- Storage pools

- Volume Placement Strategies

In this topic:
