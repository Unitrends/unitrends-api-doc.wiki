# (PUT)/date-time

## Description

Updates the date/time, timezone, and NTP server configuration for the specified system.  if NTP is enabled, an NTP daemon runs and date/time cannot be changed directly.  If NTP is not enabled, the date/time elements (day, hour, minute, month, year) must be specified.

## Request

### Syntax

```
PUT /api/date-time/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Index | Value | Type | Required
--- | --- | --- | ---
year | current year | long | only if ntp is not enabled
month | current month | long | only if ntp is not enabled
day | current day | long | only if ntp is not enabled
hour | current hour | long | only if ntp is not enabled
minute | current minute | long | only if ntp is not enabled
second | current second | long | only if ntp is not enabled
tz | current timezone | string | optional only if ntp is not enabled
ntp | array of ntp settings | array | optional only if ntp is not enabled

The NTP array passed in is:

Index | Value | Type | Required
--- | --- | --- | ---
enabled | using NTP | boolean | optional, pass in to change NTP status
local | is local time source being used? | boolean | optional
sync | sync clock with ntp server before starting ntpd or not | boolean | optional
servers | array of ntp servers as strings | array of strings | optional

### Response

200 success

#### Parameters


### Examples

#### Sample Request

```
PUT /api/date-time/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
    "year": 2014,
    "month": 9,
    "day": 26,
    "hour": 4,
    "minute": 26,
    "second": 4,
    "tz": "America/New_York",
    "ntp": {
        "enabled": true,
        "local": true,
        "sync": false,
        "servers": [
            "0.centos.pool.ntp.org",
            "1.centos.pool.ntp.org",
            "2.centos.pool.ntp.org"
        ]
    }
}

```

#### Sample Response

HTTP Status: 200 (OK)

Failed date time configuration changes will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
