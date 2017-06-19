# (GET)/archive/media/configurable

## Description

**TBD** for returning tape configuration information.

## Request

### Syntax

```
GET /api/archive/media/configurable/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

&sid={sid} - id of the system on which we want to return the configurable media (tape or changer).

### Response

200 success

#### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
name | media name | string | always
vendor | device vendor | string | always
model | device model | string | always
serial | device serial number | string | always
type | type of device ('tape' or 'changer') | string | always
is_available | whether or not the media is set up for archive use | boolean | always
sid | system ID | long | always
system_name | system name | string | always

### Examples

#### Sample Request

```
GET /api/archive/media/configurable/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```
{
    "data": [
        {
            "sid": 1,
            "system_name": "Recovery-943-50001",
            "name": "IBM ULTRIUM-HH6 tape",
            "vendor": "IBM",
            "model": "ULTRIUM-HH6",
            "serial": "10WT025594",
            "type": "tape",
            "is_available": true
        },
        {
            "sid": 1,
            "system_name": "Recovery-943-50001",
            "name": "IBM 3573-TL changer",
            "vendor": "IBM",
            "model": "3573-TL",
            "serial": "1IBM_3573-TL_00L2U78AY180_LL0",
            "type": "changer",
            "is_available": true
        },
        {
            "sid": 1,
            "system_name": "Recovery-943-50001",
            "name": "IBM ULTRIUM-HH6 tape (#2)",
            "vendor": "IBM",
            "model": "ULTRIUM-HH6",
            "serial": "10WT024908",
            "type": "tape",
            "is_available": false
        },
        {
            "sid": 1,
            "system_name": "Recovery-943-50001",
            "name": "HP Ultrium_3-SCSI tape",
            "vendor": "HP",
            "model": "Ultrium_3-SCSI",
            "serial": "HU1064987G",
            "type": "tape",
            "is_available": true
        },
        {
            "sid": 1,
            "system_name": "Recovery-943-50001",
            "name": "HP 1x8_autoloader changer",
            "vendor": "HP",
            "model": "1x8_autoloader",
            "serial": "2000e100102000d21",
            "type": "changer",
            "is_available": true
        }
    ],
    "timestamp": 1450319188
}

```