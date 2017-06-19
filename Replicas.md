# /replicas

View and update replicas

## Resource URL

https://{applianceaddress}/api/replicas

## Related Resources

## Methods

The following methods are supported for the /replicas resource.  The first set of APIs is used when configuring a replica.

[(GET)/replicas](get_replicas)

[(GET)/replicas/supported](get_replicas_supported)

[(GET)/replicas/candidates](get_replicas_candidates)

[(GET)/replicas/targets](get_replicas_targets)

[(GET)/replicas/{id}/recovery_points](get_replica_id_recovery_points)

[(GET)/replicas/{id}/details](get_replica_id_details)

[(GET)/replicas/{id}/backup_history](get_replica_id_backup_history)

[(GET)/replicas/{id}/state](get_replica_id_state)

[(GET)/replicas/max_recovery_points](get_replicas_max_recovery_points)

[(POST)/replicas](post_replica)

[(POST)/replicas/max_recovery_points](post_replica_max_recovery_points)

[(PUT)/replicas/{id}](put_replica)

[(DELETE)/replicas/{id}](delete_replica)

The following APIs manage the operation of a replica.

[(PUT)/replicas/audit/start/{id}](put_replica_audit)

[(PUT)/replicas/audit/stop/{id}](put_replica_audit)

[(PUT)/replicas/live/start/{id}](put_replica_live)

[(PUT)/replicas/live/stop/{id}](put_replica_live)

[(PUT)/replicas/restores/stop/{id}](put_replica_restores)

[(PUT)/replicas/restores/start/{id}](put_replica_restores)