# /backups/catalog

Returns a list of backups (either direct or replicated) in a structured format, depending on user request to list them by date, or by instance, or by storage on which they are located.  This is typically used for browsing backups and in picking one or more backups for restore. 

The API will return all backups for all systems which are restorable, or they may be filtered per system as specified by its id.

## Resource URL

https://{applianceaddress}/api/backups/catalog

## Related Resources

[Restore](Restore)

## Options

The following filters are supported for the /backups/catalog:

(GET)/backups/catalog/?sid={sid} - filter the backup catalog to a particular system

(GET)/backups/catalog?replicated=true - filter the backups catalog for replicated backups

The following APIs are supported for /backups/catalog views:

[(GET)/backups/catalog/?view=day](get_backup_catalog_by_day)

[(GET)/backups/catalog/?view=instance](get_backup_catalog_by_instance)

[(GET)/backups/catalog/?view=storage](get_backup_catalog_by_storage)


