# /replication

Configure and manage replication.

## Resource URL

https://{applianceaddress}/api/replication

## Related Resources


## Methods

The following methods are supported for the /replication resource.

**The following API configures a target to be able to replicate:**

[(POST)/systems/make_target](post_systems_make_target)

[(GET)/systems/target_configuration](get_systems_target_configuration)

**The following APIs create and modify the replication configuration between a source and target:**

[(POST)/replication/target](post_replication_target)

[(GET)/replication/pending](get_replication_pending)

[(POST)/replication/source](post_replication_source)

[(GET)/replication/targets](get_replication_targets)

** The following API returns a merged list of replication and cloud archiving targets **

[(GET)/backup-copy/targets](get_backup_copy_targets)

** The following API returns a list of the currently managed systems is a valid target:**

[(GET)/replication/possible-system-targets](get_replication_possible_system_targets)

**The following APIs control the configured replication process between the source and target:**

[(PUT)/replication/suspend/target](put_replication_suspend_resume)

[(PUT)/replication/resume/target](put_replication_suspend_resume)

[(PUT)/replication/suspend/source](put_replication_suspend_resume_source)

[(PUT)/replication/resume/source](put_replication_suspend_resume_source)

[(PUT)/replication/restart](put_replication_restart)

**The following APIs remove the replication configuration between a source and target:**

[(DELETE)/replication/source](delete_replication_source)

[(DELETE)/replication/target](delete_replication_target)

**The following APIs modify replication parameters of a source and target:**

[(GET)/replication/throttle](get_replication_throttle)

[(PUT)/replication/throttle](put_replication_throttle)

[(GET)/replication/config](get_replication_configuration)

[(PUT)/replication/config](put_replication_configuration)

**The following APIs manage the replication queue:**

[(GET)/replication/queue/strategy](get_replication_queue_strategy)

[(PUT)/replication/queue/strategy](put_replication_queue_strategy)

[(GET)/replication/queue](get_replication_queue)

[(POST)/replication/queue](post_replication_queue)

[(PUT)/replication/queue](put_replication_queue)

[(DELETE)/replication/queue](delete_replication_queue)

[(POST)/replication/target-queue](post_replication_target_queue) *

**The following API returns replication asset information:**

[(GET)/replication/assets](get_replication_assets)

**The following API manually adds a backup to the replication queue:**

[(POST)/replication/add](post_replication_add)


*** added in 9.1**

