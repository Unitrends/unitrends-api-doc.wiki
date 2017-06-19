# (GET)/archive/media/settings/{device}

## Description

Returns settings for the given configurable archive device (for tape or changers)

## Request

### Syntax

```
GET /api/archive/media/settings/{device}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

device - name of device for which the settings are being retrieved

&sid={sid} - id of the system on which we want to return the media (tape or changer) settings.

### Response

200 success

#### Parameters

Arrays of settings, the array has the following parameters

Index | Value | Type | Returned
--- | --- | --- | ---
name | setting name | string | always
type | setting type; 'boolean', 'integer', 'command', 'string' | string | always
value | current setting value, as a string type(booleans are 'true' or 'false') | string | always
description | string description of setting | string | always

### Examples

#### Sample Request

```
GET /api/archive/media/settings/IBM 3573-TL changer/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```

{
    "data": [
        {
            "name": "is_available",
            "type": "boolean",
            "value": "true",
            "description": "Whether or not device can be used for archiving, either \"true\" or \"false\""
        },
        {
            "name": "available_slots",
            "type": "string",
            "value": "all",
            "description": "List of changer slots available for archiving use, from 1 to 256: \"none\", \"all\", or a range e.g. \"1,5-8,10,11,12\""
        },
        {
            "name": "unload_quiesce_time",
            "type": "integer",
            "value": "15",
            "description": "Number of seconds to wait after an unload command completes, to allow a changer to quiesce and finish the unload operation in case it returns 'ready' before it is actually finished, e.g. 10"
        },
        {
            "name": "switch_tapes_on_io_error",
            "type": "boolean",
            "value": "true",
            "description": "Whether or not to switch tapes upon an input/output error from the drive while attempting to write archive data.  If true, archiving will attempt to use the next tape; if false, the job will fail."
        },
        {
            "name": "max_command_time",
            "type": "integer",
            "value": "900",
            "description": "Maximum number of seconds to wait for tape commands to complete, e.g. 900"
        },
        {
            "name": "init_cmd",
            "type": "command",
            "value": "",
            "description": "Command(s) necessary to initialize the device"
        }
    ],
    "timestamp": 1450319004
}

```