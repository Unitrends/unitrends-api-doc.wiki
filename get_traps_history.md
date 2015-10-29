# (GET)/traps

## Description

Get a history of the traps sent by the system, optionally filtered by system id and by systrap oid.

## Request

### Syntax

```
GET /api/traps/?sid={sid}
GET /api/traps/{oid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
/{oid} | return only the traps of this oid| GET /api/traps/{oid}
&sid=<sid> | return traps for specified system id only | GET /api/traps/?sid=1

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
community | community string | string | always, defaults to _public_
description| trap description  | string | always
destination| destination address to which the trap was sent | string | always
object | trap object | string | always
object_id | trap oid | string | always
severity | severity of alert, either notice, warning, or error | int| always
status | has this alert been resolved? | int | always
system_id | system ID of trap| int | always
system_name | alert system name | string | always
time_sent | formatted date and time string of when the trap was sent | string | always
traptype | type of trap | string | always


## Examples

### Sample Request

```
GET /api/traps
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```

{
    "data": [
       {
           "community": "public",
            "description": "Backup(s) for client win20122 marked for deletion: #8165",
            "destination": "notifications.unitrends.com",
            "object": "win20122",
            "oid": "enterprises.21865.1.2.100.0.6",
            "severity": 3,
            "status": 0,
            "system_id": 1,
            "system_name": "myUEB11",
            "time_sent": "2015-09-01 12:32:22.41134",
            "traptype": "Disk state has changed"
       }
       ...
    "timestamp": 1405973039
}

```
