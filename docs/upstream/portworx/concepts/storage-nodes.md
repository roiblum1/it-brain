# Provisioning Storage Nodes in Portworx Cluster

Source: https://docs.portworx.com/portworx-enterprise/concepts/storage-nodes (Portworx Enterprise latest)

Provisioning Storage Nodes in Portworx Cluster | Portworx Enterprise Documentation

To provision nodes as storage nodes in a Portworx cluster, you can either set the `initialStorageNodes` parameter in the StorageCluster during the Portworx installation or apply the `portworx.io/provision-storage-node="true"` label to request provisioning of specific nodes as storage nodes.

In a standard installation scenario, when you don’t configure any parameters or labels in nodes, all nodes in a cluster are eligible to be storage nodes. Portworx automatically provisions storage nodes and distributes them evenly across the available zones.

After installation, a node becomes a storage node only when it has the `portworx.io/provision-storage-node="true"` label. A node without this label comes up as a storageless node.

## When to apply the label​

Use the following table to decide whether you need to add the `portworx.io/provision-storage-node="true"` label:

ScenarioAdd the label?What to do

You're installing Portworx and want every node to be a storage nodeNoInstall without adding any labels or setting `initialStorageNodes` in the StorageCluster. The Operator picks the storage nodes and labels them for you. For details, see Initial storage nodes.

You're installing Portworx and want only a certain number of storage nodesNoSet `initialStorageNodes` in the StorageCluster to the number you want, and leave the nodes unlabeled. The Operator picks and labels that many nodes, spread evenly across zones. For details, see Initial storage nodes.

You're installing Portworx and want specific nodes to be storage nodesYesLabel those nodes before you install, and don't set `initialStorageNodes` in the StorageCluster. Only the nodes you label become storage nodes. For details, see Initial storage nodes.

You're installing Portworx in a cluster with exactly two zonesYesLabel the nodes you want as storage nodes yourself. The Operator doesn't pick storage nodes in a two-zone cluster. For details, see Initial storage nodes.

You're adding a node to a running cluster and want it to be a storage nodeYesLabel the node. Without the label, it joins as a storageless node. For details, see New storage nodes in an existing cluster.

You use the cluster autoscaler or are adding a node pool, and want the new nodes to be storage nodesYesAdd the label to the node pool or machine set template, so every node created from it gets the label. For details, see New storage nodes in an existing cluster.

You use the cluster autoscaler and want the new nodes to be storagelessNoLeave the label out of the template. Don't set it to `false`: a missing label already keeps the node storageless, and the Operator treats any node that has the label, whatever its value, as a labeled node. For details, see New storage nodes in an existing cluster.

You have a disaggregated setupYesAdd the label, but only to nodes that also have the `portworx.io/node-type=storage` label.

You upgraded Portworx and have existing storage nodesNoLeave them as they are. Existing storage nodes keep their drivesets after an upgrade. For details, see Upgrades.

You're upgrading the Kubernetes platform with surge nodes, and the label is in a node pool templateNoBefore you start the upgrade, add the `portworx.io/suspend-storage-node-provisioning="true"` annotation to the StorageCluster metadata, and remove it after the upgrade is complete. Without it, the surge nodes created from the template request new storage nodes, which can orphan drivesets and cause the Portworx cluster to lose quorum. For details, see Upgrades.

A node lost its driveset to failover and you want it to be a storage node againYesFirst remove the `portworx.io/provision-storage-node-handled` label, then add the `portworx.io/provision-storage-node="true"` label if the node no longer has it. For details, see How nodes are provisioned as storage nodes.

The following sections describe each case in detail.

### Initial storage nodes​

During a new installation, the Portworx Operator decides which nodes to label based on your configuration:

- No labels and no `initialStorageNodes`: The Operator labels nodes evenly across zones. In each zone, it labels as many nodes as the zone with the fewest nodes contains. If all zones have the same number of nodes, all nodes become storage nodes.

- `initialStorageNodes` is set: The Operator labels the specified total number of nodes, distributed evenly across zones and node pools. The remaining nodes are storageless.

- You labeled specific nodes with `portworx.io/provision-storage-node="true"` before installation: The Operator doesn't label any other nodes. Only the nodes you labeled become storage nodes.

To limit the number of storage nodes, set the `initialStorageNodes` parameter either while generating a customized cluster specification in Portworx Central, or by adding the following to the generated spec:

```

spec:

  cloudStorage:

    deviceSpecs:

    ...

    initialStorageNodes: <custom-value> # Minimum value is 3

```

For example, in a cluster with 3 zones and 3 nodes per zone, if you set `initialStorageNodes` to 6, Portworx will bring up two storage nodes in each zone and add the `portworx.io/provision-storage-node="true"` label to these storage nodes. The remaining nodes will be storageless. Operator ensures that storage nodes are distributed equally across zones. If equal distribution is not possible in at least two zones, the Portworx Operator will halt the installation.

After the nodes are provisioned as storage nodes, Portworx adds the `portworx.io/provision-storage-node-handled="true"` label to them, along with the `PortworxNewStorageNodeProvisioned` condition with status `true`.

Keep the following in mind during installation:

- Don't use `initialStorageNodes` and the `portworx.io/provision-storage-node` label together. If `initialStorageNodes` is set and any node has the label, the Operator doesn't proceed with the installation.

- The Operator distributes storage nodes equally across zones. It doesn't proceed with the installation in the following cases:

- The cluster has exactly two zones, because dividing storage nodes between two zones makes the cluster more susceptible to quorum loss. Label the storage nodes yourself.

- The value of `initialStorageNodes` is less than the number of zones.

- Fewer than 3 nodes are eligible to become storage nodes, or the calculated distribution results in fewer than 3 storage nodes.

- In a disaggregated setup, the Operator considers only nodes labeled with `portworx.io/node-type=storage`.

- Setting `initialStorageNodes` is optional. The Operator applies the label only during the initial installation, and `initialStorageNodes` doesn't affect any future operation, including nodes added later.

### New storage nodes in an existing cluster​

After installation, a new node that joins the cluster comes up as a storageless node unless it has the `portworx.io/provision-storage-node="true"` label. This applies to nodes you add manually, nodes created by the cluster autoscaler, and nodes in a new node pool.

To provision an existing node as a storage node:

-
Remove the `portworx.io/provision-storage-node-handled` label from the node, if it is set:

```

kubectl label node <node-name> portworx.io/provision-storage-node-handled-

```

-
Add the `portworx.io/provision-storage-node="true"` label to the node:

```

kubectl label node <node-name> portworx.io/provision-storage-node="true"

```

To bring up autoscaled nodes or nodes in a new node pool as storage nodes, add the `portworx.io/provision-storage-node="true"` label to the node pool or machine set template. Each node created from that template starts as a storage node. See Configuring the Kubernetes cluster autoscaler to create new storage nodes automatically.

To keep autoscaled nodes storageless, omit the label from the template. Don't set the label to `false`. Setting it to `false` gains nothing, because a node without the label already comes up storageless. The Operator, however, checks only whether the label exists, not its value. During installation, a node labeled `false` counts as a labeled node, so the Operator doesn't pick storage nodes automatically, and if `initialStorageNodes` is set, it doesn't proceed with the installation.

In a disaggregated setup, only nodes labeled with `portworx.io/node-type=storage` are eligible to become storage nodes, but they aren't provisioned automatically. Add the `portworx.io/provision-storage-node="true"` label to those nodes.

You must manually ensure even distribution of storage nodes across zones or node pools.

### Upgrades​

When you upgrade Portworx, the Operator doesn't add or remove the `portworx.io/provision-storage-node` label. Existing storage nodes keep their drivesets, and you don't need to label them. If you add the label to a node that already has a non-empty driveset, Portworx doesn't provision a new storage node and reports the `FoundExistingDriveset` reason. Nodes added to the cluster after the upgrade follow the rules in New storage nodes in an existing cluster.

If the `portworx.io/provision-storage-node="true"` label is set in a node pool template and you upgrade the Kubernetes platform using the surge nodes mechanism, add the `portworx.io/suspend-storage-node-provisioning="true"` annotation to the StorageCluster metadata before starting the upgrade, and remove the annotation after the upgrade is complete. This prevents orphaned drivesets that might cause the Portworx cluster to lose quorum.

## How nodes are provisioned as storage nodes​

The `portworx.io/provision-storage-node="true"` label for a node acts as a one time request for Portworx to provision the node as a new Portworx storage node. Portworx performs safety checks to ensure all storage nodes are online, and then automatically restarts the node to bring it up as a new storage node by adding the `portworx.io/provision-storage-node-handled="true"` label to the node.

In addition, the `PortworxNewStorageNodeProvisioned` condition is also added to the node object to indicate the result. If the condition status is `true`, the storage node is provisioned successfully. If the status is `false`, the node has not been provisioned as a storage node for the either of the following reasons depending on the status result:

- StoragelessInDisaggregatedSetup - Node must remain as a storageless node in a disaggregated setup.

- FoundExistingDriveset - Cannot provision a new storage node because the current driveset `<uuid>` (2 drives) is not empty.

- MaxProvisionAttemptsReached - Cannot provision a new storage node because the node has already attempted 20 times to provision a storage node.

- RecentDriveSetActivity - Cannot provision a new storage node because the drive set `<uuid>` was (re)attached less than 15 minutes ago.

- DriveSetAttachedToOfflineNode - Cannot provision a new storage node because drive set `<uuid>` is attached to an offline (`<node-status>`) node.

Setting `portworx.io/provision-storage-node="true"` does not guarantee that the node will remain a storage node permanently. If the node later goes down and its driveset fails over to a storageless node, the returning node remains storageless when it comes back online. Portworx does not automatically reprovision another driveset on it because the node is already marked as `portworx.io/provision-storage-node-handled="true"`. The label triggers only a one-time provisioning action. Portworx doesn't continuously try to maintain a target number of storage nodes per zone, which gives you finer control and prevents unwanted automatic rebalancing. To request provisioning again, first remove the `portworx.io/provision-storage-node-handled` label, then add the `portworx.io/provision-storage-node="true"` label if the node no longer has it, as described in New storage nodes in an existing cluster. If the node still has the `portworx.io/provision-storage-node="true"` label, removing the `portworx.io/provision-storage-node-handled` label has the same effect as reapplying it.

## Converting a KVDB storageless node into a storage node​

A storage node cannot be provisioned on a storageless node that hosts the KVDB. If you need to convert a KVDB storageless node into a storage node, follow this workaround:

- Migrate the KVDB to another node, by adding the `portworx.io/metadata-node=true` label to a different node and stopping the Portworx service on the current node. This will trigger KVDB migration.

- Once the KVDB has moved, restart the Portworx service on the original node. This removes the KVDB drive from the node.

- Convert the node to a storage node, by adding the `portworx.io/provision-storage-node="true"` label to the node. Portworx will perform safety checks and, if all conditions pass, provision storage on the node.

In this topic:
