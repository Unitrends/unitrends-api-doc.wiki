# (GET)/joborders

## Description

Returns all joborders in the environment or on the specified system

Joborders that end in 'b' are backup jobs.  
Enterprise joborders end in 'e'.  
Archive joborders end in 'a'.  
Replication joborders end in 'x'.  
Restore joborders end in 'r'.  
IR joborders end in 'i'.  
FLR joborders end in 'f'.  
Certification (RDR) joborders end in 'c'.

A special type of joborder information if the type of *orphaned* is specified.  Because in prior releases, replication was determined only by a property of the application instance and not replication joborders, there can be instances on the system that are replicating but that are not included in a joborder.  A list of these instances, if they exist, is returned if the *orphaned* type is given.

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
- | | GET /api/joborders/certification
- | | GET /api/joborders/orphaned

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
- | certification - first in release 9.1 |
date_created | date created | datetime | always
last_time | last time joborder ran or 'Never' if never | string | always (not returned for replication)
next_time | next time joborder runs or 'Never' if never | string | always (not returned for replication)
enabled | indicates if joborder is enabled (1) or not (0) | int | always (ignored for replication)
status | indicates if joborder is currently running or not | string | always (not returned for replication)
- | "Idle", "Running" |
calendar_str | an array of strings that describe the backup type(s) in the joborder | array of strings | always (empty if replication)
is_nas | indicates if the job is for a NAS or not | boolean | if a "file-level" application
certication_options | array of options for certication joborders | array | required for certification joborders, disallowed for other types of joborders
- | power_on_timeout | long | required
- | service_profile_id | long | optional
- | post_custom_script | string | optional
- | post_custom_script_arguments | string | optional
copied_assets | true if the cold backup copy job is for copied assets | boolean | only if an "archive" job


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
                "calendar_str": [
                        "Mon-Fri at 10:00pm"
                ]
        },
        {
                "certification_options": null,
                "enabled": 1,
                "id": "1c",
                "name": "Certified Backup Job 1.98",
                "sid": 1,
                "status": "Normal",
                "system_name": "source",
                "type": "certification"
        }
    ],
    "timestamp": 1406458690
}



```