# /restore

Get the list of restore targets and perform restores.  This API assumes that the caller has first retrieved the list of restorable backups for perusal using the [/backups/catalog](get_backups_catalog) API, which is callable in one of 3 ways:

* By "point" or by instance.  The values returned are for each of the protected assets which have at least one restorable backup.  The information returned includes the point in times for this particular asset.
* By date.  The values returned are organized by day, and from there users can drill down into the protected assets which have restorable backups for a given day.
* By storage.  The values returned are organized by storage on which the backup resides.

For each of these types, the user can filter by system id (sid), or by backups that are replicated from another system or not.

## Resource URL

https://{applianceaddress}/api/restore

## Related Resources

[(GET)//backups/catalog](get_backups_catalog)

## Methods

The following methods are supported for the /restore resource:

[(GET)/restore/targets](get_restore_targets)

[(POST)/restore/full](post_restore_full)

[(POST)/restore/multiple](post_restore_multiple) (2)

[(POST)/restore/files](post_restore_files)

[(POST)/restore/instant](post_restore_instant)

[(POST)/restore/rollback](post_restore_rollback) (1)

[(POST)/restore/archive/full](post_restore_archive_full)

[(POST)/restore/archive/files](post_restore_archive_files)

[(GET)/restore/shares/credentials](get_restore_shares_credentials) (1)

[(PUT)/restore/shares/credentials](put_restore_shares_credentials) (1)

(1) these APIs are not supported in release 1.
(2) new in 9.1