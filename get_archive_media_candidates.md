# (GET)/archive/media/candidates

## Description

Returns the list of possible archive media types for the specified system.  This API typically works in conjunction with a partner API that returns the list of connected archive media, [(GET)/archive/media/connected](get_archive_media_connected).

## Request

### Syntax

```
GET /api/archive/media/candidates/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

&sid={sid} - id of the system on which we want to return the candidate media types.

### Response

200 success

#### Parameters

On successful execution, returns an array of possible archive media targets.  Each target is an object with the following definition:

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

### Examples

#### Sample Request

```
GET /api/archive/media/candidates/?sid=1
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
            "type": "disk"
        },
        {
            "name": "Recovery Archive",
            "type": "disk"
        },
        {
            "name": "USB",
            "type": "disk"
        },
        {
            "name": "lmc-ext",
            "type": "external"
        }
    ]
}

```
