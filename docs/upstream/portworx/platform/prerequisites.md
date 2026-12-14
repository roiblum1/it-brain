# System Requirements

Source: https://docs.portworx.com/portworx-enterprise/platform/prerequisites (Portworx Enterprise latest)

System Requirements | Portworx Enterprise Documentation

Before installing Portworx Enterprise, ensure your environment meets the minimum requirements for a stable and supported deployment. A Portworx cluster must include at least three nodes, each meeting specific hardware, software, and network requirements.

## Hardware requirements​

Each node in the Portworx cluster must meet baseline hardware specifications. These vary slightly depending on whether you're using PX-StoreV1 or PX-StoreV2. Requirements include CPU, RAM, disk space, and storage drive configuration to ensure optimal operation.

- PX-StoreV2

- PX-StoreV1

HardwareRequirements

CPUMinimum 8 Cores | Recommended 16 Cores

RAMMinimum 8GB | Recommended 16GB

Disk
- `/var` - Minimum 30GB Free

- `/opt` - Minimum 20GB Free

Backing driveMinimum 8GB
 Recommended 128GB

Operating system root partitionUse the root disk size recommended for your operating system or Kubernetes distribution. Portworx Enterprise requires additional disk space for diagnostics, core dumps, logs, and metrics. If `/var` and `/opt` are on the root partition, add their space requirements listed in the Disk row to the recommended root disk size. For more information, see Disk space that Portworx uses.

Storage drivesStorage drives must be unmounted block storage: raw disks, drive partitions, or cloud block storage.

Network connectivity
Bandwidth:

- 10 Gbps recommended

- 1 Gbps minimum

Latency requirements for synchronous replication: less than 10ms between nodes in the cluster.

Node typeBare metal and virtual machine (VM)

HardwareRequirements

CPUMinimum 4 Cores | Recommended 8 Cores

RAMMinimum 4GB | Recommended 8GB

Disk
- `/var` - Minimum 30GB Free

- `/opt` - Minimum 20GB Free

Backing driveMinimum 8GB
 Recommended 128GB

Operating system root partitionUse the root disk size recommended for your operating system or Kubernetes distribution. Portworx Enterprise requires additional disk space for diagnostics, core dumps, logs, and metrics. If `/var` and `/opt` are on the root partition, add their space requirements listed in the Disk row to the recommended root disk size. For more information, see Disk space that Portworx uses.

Storage drivesStorage drives must be unmounted block storage: raw disks, drive partitions, LVM, or cloud block storage.

Network connectivity
Bandwidth:

- 10 Gbps recommended

- 1 Gbps minimum

Latency requirements for synchronous replication: less than 10ms between nodes in the cluster.

Node typeBare metal and virtual machine (VM)

### Disk space that Portworx uses​

Portworx Enterprise uses node disk space to store diagnostics, core dumps, logs, and metrics. Allocate this space in addition to the disk space required by your operating system and container images.

- Diagnostics: On large clusters, full and automatically generated diagnostics bundles can be large, and periodic pod diagnostics add to this. Portworx stores these bundles in `/var/cores` and automatically deletes older bundles. Because multiple bundles can accumulate before Portworx deletes them, allocate enough disk space for several bundles. This does not include individual core dumps or trace files.

- Core dumps, traces, and other logs: Portworx also stores these files in `/var/cores`. Individual core dumps can be large.

- Prometheus data: If persistent storage is not configured for Prometheus, it stores data in an `emptyDir` volume on the node running the Prometheus pod. This volume uses space on the root partition unless `/var` is on a separate disk.

- Debug logging: Enabling debug logging increases log storage requirements. Allocate additional disk space before enabling it.

If the root partition runs out of space, Kubernetes can evict pods because of disk pressure.

## Software requirements​

Each node in the Portworx cluster must meet the necessary software requirements, including a supported Linux kernel version, container runtime, and key-value store configuration. Portworx also depends on specific system utilities and settings, such as having swap disabled and NTP enabled, to ensure reliable and consistent cluster behavior.

- PX-StoreV2

- PX-StoreV1

SoftwareRequirements

Linux kernel and distro
Kernel version 4.20 or later.
 To check if your Linux distro and kernel are supported, see Supported Kernels.

 Note: During installation, Portworx automatically pulls the `dmsetup`, `mdadm`, `lvm2`, `thin-provisioning-tools`, `augeas-tools` packages from distribution-specific repositories. This is a mandatory requirement and installation will fail if this prerequisite is not met.

Key-value store
Portworx needs a key-value store to perform its operations. As such, install a clustered key-value database (`kvdb`) with a three-node cluster.

 You can also use Internal KVDB during installation. In this mode, Portworx creates and manages an internal key-value store (KVDB) cluster.

 If you plan to use your own KVDB, refer to KVDB for Portworx for details on recommendations for installing and configuring a KVDB cluster.

Disable swap
Disable swap on all nodes that will run the Portworx software. Ensure that the swap device is not automatically mounted on server reboot.

Network Time Protocol (NTP)
All nodes in the cluster should be in sync with NTP time. Any time drift between nodes can cause unexpected behavior, impacting services.

Key Management Service (KMS)
If you plan to use a KMS to store encryption keys, secrets, or credentials for features such as CloudSnap, volume encryption, or cloud provider credentials during Portworx Enterprise installation, you must first configure Portworx Enterprise to authenticate with the selected KMS. For more information, see Set Up Key Management and Encrypt Portworx Volumes.

SoftwareRequirements

Linux kernel and distro
Kernel version 4.18 or later.
 To check if your Linux distro and kernel are supported, see Supported Kernels.

Key-value store
Portworx needs a key-value store to perform its operations. As such, install a clustered key-value database (`kvdb`) with a three-node cluster.

 You can also use Internal KVDB during installation. In this mode, Portworx creates and manages an internal key-value store (KVDB) cluster.

 If you plan to use your own KVDB, refer to KVDB for Portworx for details on recommendations for installing and configuring a KVDB cluster.

Disable swap
Disable swap on all nodes that will run the Portworx software. Ensure that the swap device is not automatically mounted on server reboot.

Network Time Protocol (NTP)
All nodes in the cluster should be in sync with NTP time. Any time drift between nodes can cause unexpected behavior, impacting services.

Key Management Service (KMS)
If you plan to use a KMS to store encryption keys, secrets, or credentials for features such as CloudSnap, volume encryption, or cloud provider credentials during Portworx Enterprise installation, you must first configure Portworx Enterprise to authenticate with the selected KMS. For more information, see Set Up Key Management and Encrypt Portworx Volumes.

## Supported hypervisor versions​

HypervisorSupported Versions

VMware vSphere

- Version 7.0

- Version 8.0

## OpenShift Virtualization​

Portworx Enterprise supports deployment on virtual clusters (hosted clusters) created on top of KubeVirt VMs running in OpenShift Virtualization. For installation instructions, see How to deploy OpenShift hosted clusters with Portworx.

## Network requirements​

Portworx runs as a systemd service on the worker nodes and uses host networking for node communication. It requires specific ports to be open for node communication, storage operations, and telemetry. These vary slightly between Kubernetes and OpenShift environments.

### East-to-West (Internal TCP Ports)​

KubernetesOpenShiftDescription

900117001Management port [REST]

900217002Node-to-node port [gossip] - TCP and UDP

900317003Storage data port

900417004Namespace [RPC]

901217009Node-to-node communication port [gRPC]

901317010Namespace driver [gRPC]

901417011Diags server port [gRPC]

901817015KVDB peer-to-peer port [gRPC]
Required only when using the internal KVDB.

901917016KVDB client service [gRPC]
Required only when using the internal KVDB.

902017017gRPC SDK server [REST]

902117018gRPC SDK gateway [REST]

902217019Health monitor [REST]

902417021Telemetry log uploader (Portworx version 2.13.7 and earlier) [gRPC]

902917021Telemetry log uploader (Portworx version 2.13.8 and later) [gRPC]

900617024Node liveness service
Required when Kube Datastore (KDS) dynamic pools are enabled.

1200120001Telemetry metrics collector [gRPC]

1200220002Telemetry phone home [HTTP]

### External KVDB (etcd)​

If you use an external KVDB, all Portworx nodes must be able to connect to the etcd cluster. Portworx initiates these connections and does not listen on the etcd port.

Allow connections to the port specified in the KVDB endpoint URL, such as `etcd://<etcd-host>:<port>`. The default etcd port is `2379`.

This requirement applies to both Kubernetes and OpenShift .

### Outbound​

note

Outbound connections are not applicable for air-gapped environments.

TypeTCP Port(s)ScopeDestination host(s)Description

Install / Upgrade443Portworx install and version updates`install.portworx.com`
`mirrors.portworx.com`Retrieves install spec, helper scripts, and downloads Portworx kernel modules.

License activation443PAYG licensing`rest.zuora.com`Usage reporting and license retrieval.

License activation443PAYG licensing`flex1327.compliance.flexnetoperations.com`Required for licensing.

Telemetry443Cluster registration and metrics`register.cloud-support.purestorage.com`
`rest.cloud-support.purestorage.com`Registers cluster and uploads usage metrics.

Telemetry443 / 80Event log uploads`logs-01.loggly.com`Sends Portworx log events to Portworx Support.

Snapshots / Backups443CloudSnaps, backups, restoresYour snapshot and backup storage target, such as an object store (S3, S3-compatible, or other supported bucket types) or an NFS server.Persists snapshots and backup data.

## Supported Kubernetes versions​

For information on the Kubernetes versions supported by Portworx, see Supported Kubernetes Versions.

## What to do next​

Install Portworx in your environment. For more information, see Installing Portworx Enterprise.

In this topic:
