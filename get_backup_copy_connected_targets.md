# (GET)/backup-copy/connected_targets

## Description

Returns the list of the backup copy targets (archive media and replication target systems) connected to the specified system.  This API is an extension of the archiving media API, [(GET)/archive/media/connected](get_archive_media_connected).

## Request

### Syntax

```
GET /api/backup-copy/connected_targets/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

&sid={sid} - id of the system on which we want to return the connected media objects.

### Response

200 success

#### Parameters

On successful execution, returns an array of connected archive media targets.  Each target is an object with the following definition:

Index | Value | Type | Returned
--- | --- | --- | ---
name | name of media | string | always
- | a pre-defined string, e.g., "Recovery Archive", "eSATA", "USB" |
- | a custom name for configurable (tape) media |
- | the name of the storage for external archive media |
- | the target system hostname for a replication target |
type | media type | string | always
- | disk |
- | tape |
- | changer |
- | external |
- | replication_target |
is_busy | whether or not the media is in use | boolean | always if type is not "replication_target", never if type is "replication_target"
is_mounted | whether or not the media is mounted | boolean | always if type is not "replication_target", never if type is "replication_target"
is_initialized | whether or not the media is initialized | boolean | always if type is not "replication_target", never if type is "replication_target"
activity | activity status for the media | string | always if type is not "replication_target", never if type is "replication_target"
- | Idle |
- | Scanning - scanning media for information |
- | Archiving |
- | Restoring |
- | Importing Catalog |
- | (Unknown) |
is_infinite | is this infinitely sized (infinitely expandable) storage (true for cloud, false for others) | boolean | always if type is not "replication_target", never if type is "replication_target"
mb_size | size of the media in MB | long | always if type is not "replication_target", never if type is "replication_target"
mb_free | free space on the media in MB | long | always if type is not "replication_target", never if type is "replication_target"
mb_used | used space on the media in MB | long | always if type is not "replication_target", never if type is "replication_target"
media_serials | comma-separated list of serial numbers, may be 4 on an Recovery Archive | string | always if type is not "replication_target", never if type is "replication_target"
media_label | label on the media | string | always if type is not "replication_target" (may be ""), never if type is "replication_target"
target_id | ID of the target | long | always if type is "replication_target", never if type is not "replication_target"
host | Hostname of the target | string | always if type is "replication_target", never if type is not "replication_target"
target_type | what type of replication target the system is | string | always if type is "replication_target", never if type is not "replication_target"
-| appliance" or "Unitrends_cloud"
target_version | what version the target is running | string | always if type is "replication_target", never if type is not "replication_target"
status | current status of the target | string | always if type is "replication_target", never if type is not "replication_target"
- | ......pending, accepted, rejected, failed, complete |
created | date of when the request arrive | string | always if type is "replication_target", never if type is not "replication_target"
message | a message from target configuration | string | always if type is "replication_target" (may be ""), never if type is not "replication_target"
is_replication_suspended | if target has suspended the source from replicating data | string | always if type is "replication_target", never if type is not "replication_target"
suspend_toggled | date of when the target changed the suspended state | string | always if type is "replication_target", never if type is not "replication_target"

### Examples

#### Sample Request

```
GET /api/backup-copy/connected_targets/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```

{
  "data": [
    {
      "name": "AndrewArchive",
      "is_busy": false,
      "is_mounted": true,
      "is_initialized": true,
      "is_infinite": false,
      "seed_ok": true,
      "activity": "Idle",
      "mb_size": 20470,
      "mb_used": 11086,
      "mb_free": 9384,
      "media_serials": "a797864e-ed91-11e3-948b-000c29fa8721",
      "media_label": "",
      "type": "external"
    },
    {
      "target_id": 1,
      "host": "REST_API_UEB",
      "target_type": "appliance",
      "target_version": "9.0.0-0.201508030203.CentOS6",
      "status": "complete",
      "created": "07\\/30\\/2015 11:50:44 am",
      "message": "Migrated on upgrade to release 9.0.0 on Thu Jul 30 11:50",
      "is_replication_suspended": false,
      "suspend_toggled": "07\\/30\\/2015 02:34:44 pm",
      "type": "replication_target",
      "name": "REST_API_UEB"
    }
  ],
  "timestamp": 1438718101
}

```
