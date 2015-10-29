# (GET)/inventory/sync

## Description

Get the inventory sync status for the specified system, returns same data as [(GET) /summary/current](get_summary_current).

## Request

### Syntax

```
GET /api/inventory/sync/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
?sid={sid} | return only the inventory status of the specified system

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
alert_count | number of open alerts | int | always
sync_last | last time synced (if available), date time string | string or null if never sync'ed
sync_progress | percentage of sync complete | int | always
sync_running | true if the sync is still running, false if not | boolean | always

## Examples

### Sample Request

```
GET /api/inventory/sync/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```

{
    alert_count: 6
    sync_last: null
    sync_progress: 86
    sync_running: true
}

```
