# Kube Datastore Volume Placement

Source: https://docs.portworx.com/portworx-enterprise/operations/kube-datastore-3.7.2/kds-volume-placement (Portworx Enterprise latest)

Kube Datastore Volume Placement | Portworx Enterprise Documentation

Portworx Enterprise automatically creates and manages Kube Datastores (KDS) for FlashArrays used by the cluster. You can control which FlashArray backs a storage pool.

This topic describes how to:

- Select the KDS that provides capacity for storage pools.

- View Kube Datastores and identify the FlashArray associated with each pool.

## Select the KDS for storage pools​

Each KDS is backed by one FlashArray. Portworx creates a KDS when the first storage pool is provisioned on a FlashArray, and it adds later pools on that array to the same KDS. To select the KDS for a storage pool, set the `storage_backend` parameter in the device specification to the name or management endpoint of the FlashArray that backs the KDS.

You can select a KDS:

- when installing Portworx Enterprise, or

- when adding storage pools to an existing cluster.

### Create a storage pool on a FlashArray added to an existing cluster​

If you add a FlashArray to an existing cluster, you can create storage pools on that array.

note

To add a storage pool, the node must be in pool maintenance mode. Node maintenance mode alone is not sufficient. Otherwise, the command fails with the `Requires pool maintenance mode` error. For more information, see Storage pool maintenance.

To create a storage pool, run the following command on each storage node where you want to provision the pool:

```

pxctl service drive add --newpool --spec size=<size>,storage_backend=<fa-name>

```

Replace:

- `<size>` with the pool size.

- `<fa-name>` with the FlashArray name.

Portworx creates a KDS when the first storage pool is provisioned on the new FlashArray. Additional pools created on that FlashArray are added to the same KDS.

After you create the storage pools, label them as static or dynamic, and provision volumes by using StorageClasses that reference VPS rules. This keeps volumes that prevent pool failover on static pools and maintains dynamic pool failover eligibility. For more information, see Control Static and Dynamic Pools by Using VPS.

## View Kube Datastores and storage pools​

After provisioning storage pools, you can verify which Kube Datastores exist in the cluster and identify the FlashArray associated with each pool.

### List Kube Datastores​

To list the Kube Datastores in your cluster, run:

```

pxctl kubedatastore list

```

You can also use the `kds` alias:

```

pxctl kds list

```

The output is similar to the following:

```

NAME            SIZE            AVAILABLE       USED    PROVISIONED     NUMBER OF POOLS

ph530-a25       882 GiB         838 GiB         44 GiB  0 B             6

```

The output shows the capacity and number of storage pools associated with each KDS.

note

The `AVAILABLE` value represents the total available capacity across all pools in a KDS.

Because this capacity is distributed across multiple pools, the maximum size of an individual volume can be smaller than the reported `AVAILABLE` value.

For more information, see pxctl kubedatastore.

### Identify the Kube Datastore and FlashArray for a storage pool​

To identify the KDS and FlashArray associated with a storage pool, run:

```

pxctl service pool show

```

For each pool, check the following fields:

FieldDescription

`kube_datastore`Name of the KDS that contains the pool.

`kube_datastore_id`UUID of the FlashArray that backs the KDS.

`Drives`Device path of the FlashArray volume that provides storage capacity to the pool.

`Dynamic Pool`Indicates whether the pool supports dynamic pool failover.

## Related topics​

- Kube Datastore

- Portworx Enterprise StorageClass

- Volume Placement Strategies

- pxctl kubedatastore

In this topic:
