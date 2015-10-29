# (GET)/archive/media/connected

## Description

Returns the list of the archive media connected to the specified system.  This API typically works in conjunction with a partner API that returns the list of possible archive media, [(GET)/archive/media/candidates](get_archive_media_candidates).

## Request

### Syntax

```
GET /api/archive/media/connected/?sid={sid}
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
type | media type | string | always
- | disk |
- | tape |
- | changer |
- | external |
is_busy | whether or not the media is in use | boolean | always
is_mounted | whether or not the media is mounted | boolean | always
is_initialized | whether or not the media is initialized | boolean | always
activity | activity status for the media | string | always
- | Idle |
- | Scanning - scanning media for information |
- | Archiving |
- | Restoring |
- | Importing Catalog |
- | (Unknown) |
is_infinite | is this infinitely sized (infinitely expandable) storage (true for cloud, false for others) | boolean | always
mb_size | size of the media in MB | long | always
mb_free | free space on the media in MB | long | always
mb_used | used space on the media in MB | long | always
media_serials | comma-separated list of serial numbers, may be 4 on an Recovery Archive | string | always
media_label | label on the media | string | always, may be ""

### Examples

#### Sample Request

```
GET /api/archive/media/connected/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```

{
    "data": [
        {
            "name": "eSATA",
            "type": "disk",
            "is_busy": false,
            "is_mounted": false,
            "activity": "Idle",
            "mb_size": 8192,
            "mb_free": 2314,
            "media_serials": "aaar32h43k-ahrek00000192",
            "media_label": ""
        },
        {
            "name": "lmc-ext",
            "type": "external",
            "is_busy": true,,
            "is_mounted": true,
            "activity": "Archiving",
            "mb_size": 20480,
            "mb_free": 10240,
            "media_serials": "acx-012",
            "media_label": "nas-mount"
        }
    ]
}

```
