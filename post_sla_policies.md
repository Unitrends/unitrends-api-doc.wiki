# (POST)/sla-policies

## Description

Create a new SLA Policy.  An asset may be associated with at most one SLA Policy.

## Request

### Syntax

```
POST /api/sla-policies/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Index | Value | Type | Required
--- | --- | --- | ---
name | policy name | string | always
description | policy description | string | always
app_id | application ID for this policy | int | always
sid | system ID for this policy | int | always
 | local system only at this time |
instances | an array of instance information for this policy | array | always
calendar | an array of calendar information for this policy | array | always
min_max_policy | an array of Min/Max retention information for this policy | array | always
archive | true if this policy also archives to a storage target | boolean | always
replication | true if this policy also replicates to an appliance | boolean | always
archive_retention_days | if archiving, the retention days for the sets | int | always
 | default: 0 |

The instances array is formatted as follows:

Index | Value | Type | Required
--- | --- | --- | ---
name | same as asset name | string | always
id | instance ID | long | always
incl_list | inclusion list for this instance | array  of strings | depends on asset type
excl_list | exclusion list for this instance | array of strings | depends on asset type

The calendar array is formatted as follows:

Index | Value | Type | Required
--- | --- | --- | ---
start_date | start date formatted as mm/dd/yyyy | string | yes
start_time | start time formatted as hh:mm:ss am/pm | string | alyesways
recurrence | recurrence time in minutes | long | yes
begin_hour | start hour (0-24)  on which backups are to be run | int | yes
end_hour | end hour (0-24) on which backups are to be run | int | yes


The min_max_policy array is formatted as follows:

Index | Value | Type | Required
--- | --- | --- | ---
legal_hold | the number of days backups of this instance are to be held | int | always (0 = not set)
retention_max | backups are deleted after this number of days | int | always (0 = not set)
retention_min | warn if less than this many days of backups | int | always (0 = not set)

## Response

### Parameters

## Example

### Sample Request

```
POST /api/sla-policies/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
    "app_id": "1",
    "archive": false,
    "archive_retention_days": 0,
    "calendar": [
        {
            "begin_hour": 5,
            "end_hour": 24,
            "recurrence": 120,
            "schedule_run": 0,
            "start_date": "03/31/2017",
            "start_time": "03:00 am"
        }
    ],
    "description": "Silver Policy",
    "instances": [
        {
            "excl_list": [],
            "id": 331,
            "incl_list": [],
            "name": "exch",
            "nodeId": "1_121_1_331",
            "os_type_id": 42,
            "rules": ""
        }
    ],
    "min_max_policy": {
        "legal_hold": 0,
        "retention_max": 14,
        "retention_min": 4
    },
    "name": "Silver",
    "replication": true,
    "sid": "1",
    "type": "policy"
}


```

### Sample Response

Successful creation of a new SLA Policy and associated Backup and Copy Jobs:

HTTP Status: 201 (Created)

Result Object:
```
{
   "result": [
       {
           "backup_job": "_SLA:Silver (Backup)",
           "replication_job": "_SLA:Silver (Hot)"
       }
   ]
}

```