# (GET)/summary/counts

## Description

Get count status for the system for the backup, restore, replication, and archive subsystems.  The user can either get all of the counts, or return just the counts for a specified subsystem.

## Request

### Syntax

```
GET api/summary/counts or
GET api/summary/counts/{subsystem}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

_Subsystem_ may be one of the following strings: backup, replication, replicated_backup, restore, archive, wir (windows instant recovery clients), or replicas (VMware).

The backup subsystem only counts "direct-attached" backups and instances, i.e., non-replicated backups, and doesn't include the system client in the counts of protected and non-protected instances.

The replicated_backup subsystem only counts backups and instances from the perspective of a target, so it reports backups that are replicated to the target from all sources, and instances protected on the target for all sources.  The replicated_backup subsystem includes the System Metadata instances from each source in the counts of protected and non-protected instances.

The replication subsystem metrics are from the point of view of a source, counting the number of replication errors and instances configured to replicate

### Response

200 success with an array of count information.

#### Parameters

Subsystem | Name | Description | Type | Returned
--- | --- | --- | --- | ---
backup | backup_errors | number of backup errors in the past 7 days | int | always
- | backup_not_protected | instances that are not protected | int | always
- | backup_protected | instances that are protected by at least 1 successful backup | int | always
- | last_updated | time of last update | string | always
 | | |
replication | replication_errors | number of replication errors in the past 7 days | int | always
- | replication_protected | number of instances that are configured to replicate | int | always
- | last_updated | time of last update | string | always
 | | |
replicated_backup | replicated_backup_errors | backups replicated to the target from all sources that have errors | int | always
- | replicated_backup_protected | number of instances replicated from all sources with at least one successful backup | int | always
- | replicated_backup_not_protected | number of instances replicated from all sources that only have failed backups  | int | always
- | last_updated | time of last update | string | always
 | | |
restore | restore_active | number of currently active restores; file-level, application, BareMetal restores | int | always
- | restore_active_flr | number of active FLR sessions | int | always
- | restore_active_ir | number of active IR sessions | int | always
- | restore_recent | number of restores over the past 7 days | int | always
- | last_updated | time of last update | string | always
 | | |
archive | archive_errors | number of archive errors in the past 7 days | int | always
- | archive_protected | instances successfully archived in the past 7 days | int | always
- | last_updated | time of last update | string | always
 | | |
wir | wir_errors | number of errors restoring backups to wir clients in the past 7 days | int | always
- | wir_protected | number of clients protected by wir | int | always
- | last_updated | time of last update | string | always
| | |
replicas | replica_errors | number of errors restoring backups to replica clients in the past 7 days | int | always
- | replica_protected | number of clients protected by vmware replica | int | always
- | last_updated | time of last update | string | always

### Examples

#### Sample Request

```
GET api/summary/counts/backup/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response
```
{
    "backup_errors": 3,
    "backup_not_protected": 26,
    "backup_protected": 1,
    "last_updated": "11/25/2015 01:45:01 pm"
}

```

#### Sample Request

```
GET api/summary/counts/restore/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response
```
{
    "restore_active_flr": 1,
    "restore_active_ir": 0,
    "restore_active": 2,
    "restore_recent": 3,
    "last_updated": "11/25/2015 01:45:01 pm"
}

```