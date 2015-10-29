# /backups/catalog

Returns a list of backups (either direct or backup copies) in a structured format, depending on user request to list them by date, or by instance, or by storage on which they are located.  This is typically used for browsing backups and in picking one or more backups for restore. 

The API will return all backups for all systems which are restorable, or they may be filtered per system as specified by its id.

## Resource URL

https://{applianceaddress}/api/catalog


## Options

The following filters are supported for the /catalog:

(GET)/backups/catalog/?sid={sid} - filter the backup catalog to a particular system

(GET)/backups/catalog/backups - filter the backups catalog for direct backups

(GET)/backups/catalog/archives - filter the backups catalog for backup copies

The following APIs are supported for /catalog views:

[(GET)/catalog/?view=day](get_catalog_by_day)

[(GET)/catalog/?view=instance](get_catalog_by_instance)

[(GET)/catalog/?view=storage](get_catalog_by_storage)
