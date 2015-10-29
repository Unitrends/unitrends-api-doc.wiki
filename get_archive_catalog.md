# /archive/catalog

Returns a list of archives structured format, depending on user request to list them by date, or by instance, or by archive target on which they are located.  This is typically used for browsing archives and in picking one or more archives or sets for restore.  This API can also be called as a restore resource, specifically /restore/points, /restore/clients, /restore/days, and /restore/storage.

The API will return all archives for all systems which are restorable, or they may be filtered per system as specified by its id.

## Resource URL

https://{applianceaddress}/api/archive/catalog _OR_
https://{applianceaddress}/api/restore/{view}

## Related Resources

[Restore](Restore)

## Options

The following options are supported for the /catalog resource:

(GET)/archive/catalog/?sid={sid} - filter the backup catalog to a particular system

[(GET)/archive/catalog/?view=day](get_archive_catalog_by_day)

[(GET)/restore/days](get_backup_catalog_by_day)

[(GET)/archive/catalog/?view=instance](get_archive_catalog_by_instance)

[(GET)/restore/clients](get_catalog_by_instance)

[(GET)/archive/catalog/?view=storage](get_archive_catalog_by_storage)

[(GET)/restore/storage](get_catalog_by_storage)
