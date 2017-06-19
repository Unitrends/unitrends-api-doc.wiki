# (GET)/summary/current

## Description

Get current status of global system information.

## Request

### Syntax

```
GET api/summary/current
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

None

### Response

200 success

#### Parameters

Name | Description | Type | Returned
--- | --- | --- | ---
alert_count | number of open alerts | int | always
sync_last | date/time of last inventory sync | string | always
sync_progress | percentage complete of current sync or 0 if not running | int | always
sync_running | indicates whether or not a sync is running | boolean | always
max_severity | indicates maximum alert severity | string | always (false if alert count is zero)


### Examples

#### Sample Request

```
GET api/summary/current/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response
```
{
    "alert_count": 4,
    "sync_last": "July 5, 2014, 2:16 p.m.",
    "sync_progress": 0,
    "sync_running": false,
    "max_severity": "warning"
}

```