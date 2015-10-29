# (GET)/joborders

## Description

Returns all joborders in the environment or on the specified system

## Request

### Syntax

```
GET /api/joborders
GET /api/joborders/?sid={sid}
GET /api/joborders/{type}/?sid={sid}
GET /api/joborders/{id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
/{id}| return only the joborders specified by id | GET /api/joborders/22
/{type} | return only the joborders specified by type | GET /api/joborders/backup
- | | GET /api/joborders/archive
- | | GET /api/joborders/replication
- | | GET /api/joborders/restore
- | | GET /api/joborders/ir
- | | GET /api/joborders/flr

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
id | joborder id | string | always
sid | system id | int | always
system_name| system name | string | always
name | joborder name | string | always
type | joborder type | string | always
- | one of backup, archive, replication | |
- | restore, ir, flr - not in Release 1 |
date_created | date created | datetime | always
last_run | last time joborder ran or 'Never' if never | string | always (not returned for replication)
next_run | next time joborder runs or 'Never' if never | string | always (not returned for replication)
enabled | indicates if joborder is enabled (1) or not (0) | int | always (ignored for replication)
status | indicates if joborder is currently running or not | string | always (not returned for replication)
- | "Idle", "Running" |
last_status | indicates status of the last run | string | always (not returned for replication)
- | "Success", "Warning", "Failure" |
calendar_str | an array of strings that describe the backup type(s) in the joborder | array of strings | always (empty if replication)
is_nas | indicates if the job is for a NAS or not | boolean | if a "file-level" application

## Examples

### Sample Request

```
GET /api/joborders/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

HTTP Status 200 (OK)

```

{
    "data": [
        {
                "type": "Backup",
                "id": "24B",
                "sid": 1,
                "system_name": "CentOS6-Lisa",
                "name": "My schedule",
                "description": "my description",
                "date_created": "Sept 7, 2014, 1:50 p.m.",
                "enabled": true,
                "last_run": "Sept 16, 2014, 8 p.m.",
                "next_run": "Sept 17, 2014, 8 p.m.",
                "status": "Idle",
                "last_status": "Success",
                "calendar_str": [
                        "Full: Sun,Mon,Wed,Fri at 8:00pm",
                        "Incr: Every 1 hour"
                ]
        },
        {
                "type": "Backup",
                "id": 31,
                "sid": 1,
                "system_name": "CentOS6-Lisa",
                "name": "My VM schedule",
                "description": "my VM description",
                "date_created": "Sept 2, 2014, 11:30 a.m.",
                "enabled": true,
                "last_run": "Sept 16, 2014, 9 p.m.",
                "next_run": "Sept 17, 2014, 9 p.m.",
                "status": "Running",
                "last_status": "Failed",
                "calendar_str": [
                        "Full: 2nd Sun,Mon,Wed,Fri at 9:00pm",
                        "Incr: Every 15 minutes"
                ]
        },
        {
                "type": "replication",
                "id": "9x",
                "sid": 1,
                "system_name": "Sonja203-1",
                "name": "SAB rep job order integrated",
                "description": "This is a replication job order",
                "enabled": true,
                "target_id": 3,
                "target": "Sonja204",
                "date_created": "08/10/2015 04:39:04 pm",
                "calendar_str": "08/10/2015 04:39:04 pm"
        },
        {
                "type": "Archive",
                "id": "4A",
                "sid": 1,
                "system_name": "CentOS6-Lisa",
                "name": "My Archive Schedule",
                "description": "daily archive",
                "date_created": "Sept 2, 2014, 11:30 a.m.",
                "enabled": true,
                "last_run": "Sept 16, 2014, 10 p.m.",
                "next_run": "Sept 17, 2014, 10 p.m.",
                "status": "idle",
                "last_status": "Success",
                "calendar_str": [
                        "Mon-Fri at 10:00pm"
                ]
        }
    ],
    "timestamp": 1406458690
}



```