# Limitations of KDS Dynamic Pools

Source: https://docs.portworx.com/portworx-enterprise/operations/kube-datastore-3.7.2/kds-limitations (Portworx Enterprise latest)

Limitations of KDS Dynamic Pools | Portworx Enterprise Documentation

Consider the following limitations before enabling dynamic pools:

- Dynamic pools do not automatically fail over when Portworx is stopped using `px/service=stop` or repeatedly restarts on a node.
Pool failover occurs only when the node is detected as down. As long as the node passes the liveness check, the pools remain on that node. To trigger pool failover, reboot the affected node or manually migrate the pools by running `pxctl service pool migrate --node <node-id>`.

- Dynamic pools do not fail over while a high-availability (HA) update is in progress on a volume in the pool.
To cancel an ongoing HA update, run `pxctl volume ha-update --cancel` and retry the update after the pool failover completes. For more information, see Pool failover is blocked by an HA update.

- Dynamic pools containing PX-Fast volumes do not fail over unless all nodes in the cluster run PX fuse kernel driver version 3.7.2 or later.

- Dynamic pools do not fail over while the pool is in maintenance mode or a pool resize is in progress.
Exit pool maintenance mode or wait for the resize to complete before attempting failover.

- Dynamic pools do not fail over while a volume attachment operation is in progress for a volume in the pool.

- Dynamic pools do not fail over while rebalance is moving another pool from the same node.

- If the cluster-wide failover concurrency limit is reached, Portworx defers additional pool failovers until capacity becomes available. Deferred pools are not automatically retried for CLI triggered pool failovers.

- Dynamic pools do not fail over if all eligible destination nodes have reached the maximum number of pools per node.

- Dynamic pool do not failover during active CloudSnap backup or restore operations. If a pool fails over during these operations, the backup or restore might fail and must be retried.

- Pool failover or dynamic pool rebalance during Rapid VM Migration with `XCOPY` can cause the data copy to fail. Pause both pool failover and dynamic pool rebalance before starting the migration, and resume them after the migration completes. For more information, see Step 6: Pause pool failover and rebalance.

- Dynamic pools do not support SharedV4 volumes.

- Dynamic pools do not support volumes that use journaling. To make a pool dynamic, disable journaling on these volumes. For more information, see A pool is not dynamic because a volume uses journaling.

- Dynamic pools do not support node journal devices configured with `journalDeviceSpec: auto` or `-j auto`. Portworx does not support removing an existing node journal device in place.

- Dynamic pools do not support smart and parallel upgrades.

- Dynamic pools require one FlashArray Cloud Drive (FACD) per pool. Clusters containing multi-drive pools cannot be upgraded to a configuration with dynamic pools enabled.

## Related topics​

- Scale Limits for KDS Dynamic Pools

- Manage Dynamic Pool Failover

- Pool placement and rebalance

In this topic:
