# /archive

Configure and manage archive media, sets, and archived backups.

## Resource URL

https://{applianceaddress}/api/archive

## Related Resources


## Methods

The following methods are supported for the /archive resource.

**The first set of APIs are used in managing archive media:**

[(GET)/archive/media/connected](get_archive_media_connected)

[(GET)/archive/media/candidates](get_archive_media_candidates)

[(GET)/archive/media/configurable](get_archive_media_configurable)  - _tape only, not supported in Release 1_

[(GET)/archive/media/settings/{device}](get_archive_media_settings) -  _tape only, not supported in Release 1_

[(GET)/archive/media/library/{device}](get_archive_media_library) -  _tape only, not supported in Release 1_

[(PUT)/archive/media/settings/{device}](put_archive_media_settings) -  _tape only, not supported in Release 1_

[(PUT)/archive/media/mount/{media}](put_archive_media_mount_unmount)

[(PUT)/archive/media/unmount/{media}](put_archive_media_mount_unmount)

[(PUT)/archive/media/prepare/{media}](put_archive_media_prepare)

[(GET)/archive/media/sets/{media}](get_archive_media_sets)


**The next set of APIs handle management of the archive catalog **

[(POST)/archive/catalog](post_archive_catalog)

[(DELETE)/archive/catalog/{set-id}](delete_archive_catalog)

[(GET)/archive/catalog](get_archive_catalog)


**The next set of APIs test and run archive jobs:**

[(PUT)/archive/check](put_archive_check)

[(PUT)/archive](put_archive)

Please see the [job-order APIs](Job-Orders) for definitions of archive joborders and scheduling.


**The next API is used when gathering archives for group restore:**

[(GET)/archive/related](get_archive_related)


**The next set of APIs manage archive sets on the system:**

[(GET)/archive/sets](get_archive_sets)

[(GET)/archive/sets/{id}](get_archive_sets)

[(POST)/archive/status](post_archive_status)

[(POST)/archive/status/{id}](post_archive_status)

[(POST)/archive/search](post_archive_search)

[(GET)/archive/files/{id}](get_archive_files)
