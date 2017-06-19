# /joborders

Joborders are system objects that represent grouped tasks.  For example, for backups or archiving, joborders are essentially schedules.  For replication, as they are not scheduled activities, joborders are a way to aggregate the replication configuration property on each of the instances in the joborder.  For restores, joborders are a way to capture the restore options in a container for subsequent usage (restore joborders this will not be supported in the first release).

Joborders can be enabled or disabled.  For a replication joborder, this suspends replication to the selected target.  Targets could be specified at the joborder level, but currently a single source can replicate to only one target so suspending the joborder in effect suspends replication for the source.

## Resource URL

https://{applianceaddress}/api/joborders

## Related Resources

None.

## Methods

The following methods are supported for the /joborders resource.  For backups and archiving, a joborder is the same as the backup or archive schedule.  For replication, the joborder is a wrapper around the instance setting as to whether or not it will replicate.  Replication joborders do not have an explicit schedule.

Restore joborders are not supported in Release 1.

[(GET)/joborders](get_joborders)

[(GET)/joborders/{id}](get_joborders_id)

[(POST)/joborders](post_joborder)

[(PUT)/joborders/{id}](put_joborder)

[(PUT)/joborders/enable/{id}](put_joborder_enable_disable)

[(PUT)/joborders/disable/{id}](put_joborder_enable_disable)

[(PUT)/joborders/run/{id}](put_joborder_run)

[(PUT)/joborders/test/{id}](put_joborder_test) (certification only)

[(PUT)/joborders/failover/{id}](put_joborder_failover) (certification only)

[(PUT)/joborders/commit/{id}](put_joborder_commit) (certification only)

[(POST)/joborders/copy/{id}](post_joborder_copy)

[(DELETE)/joborders/{id}](delete_joborder)


## Response

