# /reports

View reports, manage custom reports

## Resource URL

https://{applianceaddress}/api/reports

## Related Resources


## Methods

The following methods are supported for the /reports resource:

### GET Report APIs:

#### Report APIs for Listing Available Reports

[(GET)/reports/list](get_reports) or [(GET)/reports](get_reports)

[(GET)/reports/backup/list](get_reports_backup) or [(GET)/reports/backup](get_reports_backup)

[(GET)/reports/replication/list](get_reports_replication) or [(GET)/reports/replication](get_reports_replication)

[(GET)/reports/archive/list](get_reports_archive) or [(GET)/reports/archive](get_reports_archive)

[(GET)/reports/restore/list](get_reports_restore) or [(GET)/reports/restore](get_reports_restore)

[(GET)/reports/storage/list](get_reports_storage) or [(GET)/reports/storage](get_reports_storage)

[(GET)/reports/system/list](get_reports_system) or [(GET)/reports/system](get_reports_system)

[(GET)/reports/recovery_assurance](get_recovery_assurance_reports) (From UEB-RS 9.2.0)

[(GET)/reports/recovery_assurance/{id}](get_detailed_job_report) (From UEB-RS 9.2.0)

[(GET)/reports/compliance](get_compliance_report) (From UEB-RS 9.2.0)

[(GET)/reports/compliance/{id}](get_detailed_compliance_report) (From UEB-RS 9.2.0)

[(GET)/reports/rdr_summary](get_reports_rdr_summary) (From UEB-RS 9.2.0)

#### Report APIs for Running Reports

[(GET)/reports/backup/history](get_reports_backup_history) or [(GET)/reports/backup_history](get_reports_backup_history)

[(GET)/reports/backup/protection_summary](get_reports_protection_summary) or [(GET)/reports/protection_summary](get_reports_protection_summary)

[(GET)/reports/backup/legal_hold](get_reports_backup_legal_hold) or [(GET)/reports/legal_hold](get_reports_backup_legal_hold)

[(GET)/reports/backup/failure](get_reports_backup_failure) or [(GET)/reports/backup_failure](get_reports_backup_failure)

[(GET)/reports/backup/policies](get_reports_backup_policies) (starting in Release 9.3)

[(GET)/reports/replication/capacity](get_reports_replication_capacity) or [(GET)/reports/replication_capacity](get_reports_replication_capacity)

[(GET)/reports/replication/footprint](get_reports_replication_footprint) or [(GET)/reports/replication_footprint](get_reports_replication_footprint)

[(GET)/reports/replication/history](get_reports_replication_history) or [(GET)/reports/replication_history](get_reports_replication_history)

[(GET)/reports/replication/source_history](get_reports_replication_source_history) or [(GET)/reports/replication_source_history](get_reports_replication_source_history)

[(GET)/reports/replication/target_history](get_reports_replication_target_history) or [(GET)/reports/replication_target_history](get_reports_replication_target_history)

[(GET)/reports/replication/activity](get_reports_replication_activity) or [(GET)/reports/replication_activity](get_reports_replication_activity)

[(GET)/reports/replication/protection_summary](get_reports_protection_summary) or [(GET)/reports/protection_summary](get_reports_protection_summary)

[(GET)/reports/archive/history](get_reports_archive_history) or [(GET)/reports/archive_history](get_reports_archive_history)

[(GET)/reports/archive/protection_summary](get_reports_protection_summary) or [(GET)/reports/protection_summary](get_reports_protection_summary)

[(GET)/reports/restore/history](get_reports_restore_history) or [(GET)/reports/restore_history](get_reports_restore_history)

[(GET)/reports/storage/status](get_reports_storage_status) or [(GET)/reports/storage_status](get_reports_storage_status)

[(GET)/reports/storage/data_reduction](get_reports_storage_data_reduction) or [(GET)/reports/storage_data_reduction](get_reports_storage_data_reduction)

[(GET)/reports/system/capacity](get_reports_system_capacity) or [(GET)/reports/system_capacity](get_reports_system_capacity)

[(GET)/reports/system/update_history](get_reports_update_history) or [(GET)/reports/update_history](get_reports_update_history)

[(GET)/reports/system/load_history](get_reports_load_history) or [(GET)/reports/load_history](get_reports_load_history)

### POST Report APIs:

[(POST)/reports/email](post_reports) or [(POST)/reports](post_reports)

[(POST)/reports/backup/email](post_reports_backup) or [(POST)/reports/backup](post_reports_backup)

[(POST)/reports/replication/email](post_reports_replication) or [(POST)/reports/replication](post_reports_replication)

[(POST)/reports/archive/email](post_reports_archive) or [(POST)/reports/archive](post_reports_archive)

[(POST)/reports/restore/email](post_reports_restore) or [(POST)/reports/restore](post_reports_restore)

[(POST)/reports/storage/email](post_reports_storage) or [(POST)/reports/storage](post_reports_storage)

[(POST)/reports/system/email](post_reports_system) or [(POST)/reports/system](post_reports_system)

### POST Report APIs:


[(PUT)/reports](put_reports)

### DELETE Report APIs:


[(DELETE)/reports/email](delete_reports) or [(DELETE)/reports](delete_reports)

[(DELETE)/reports/backup/email](delete_reports_backup) or [(DELETE)/reports/backup](delete_reports_backup)

[(DELETE)/reports/replication/email](delete_reports_replication) or [(DELETE)/reports/replication](delete_reports_replication)

[(DELETE)/reports/archive/email](delete_reports_archive) or [(DELETE)/reports/archive](delete_reports_archive)

[(DELETE)/reports/restore/email](delete_reports_restore) or [(DELETE)/reports/restore](delete_reports_restore)

[(DELETE)/reports/storage/email](delete_reports_storage) or [(DELETE)/reports/storage](delete_reports_storage)

[(DELETE)/reports/system/email](delete_reports_system) or [(DELETE)/reports/system](delete_reports_system)



## Response