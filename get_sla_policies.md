# (GET)/sla-policies

## Description

Returns SLA Policies for the system.

## Request

### Syntax

```
GET /api/sla-policies
GET /api/sla-policies/?sid={sid}
GET /api/sla-policies/{id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
/{id}| return only the SLA Policy specified by id | GET /api/sla-policy/2

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
id | policy id | string | always
sid | system id | int | always
system | system name | string | always
name | policy name | string | always
description | policy description | string | always, may be ""
app_id | id of application for this policy | int | always
application_name | name of application for this policy | string | always
instances | an array of instance information for this policy | array | always
calendar | an array of calendar information for this policy | array | always
min_max_policy | an array of Min/Max retention information for this policy | array | always
backup_job_id | id of the backup joborder for this policy | string | always
archive | true if this policy also archives to a storage target | boolean | always
replication | true if this policy also replicates to an appliance | boolean | always
replication_job_id | id of the replication joborder for this policy | string | if replication is true
archive_job_id | id of the archive joborder for this policy | string | if archive is true
archive_retention_days | if archiving, the retention days for the sets | int | always
 | default: 0 |

The instances array is returned as follows:

Index | Value | Type | Returned
--- | --- | --- | ---
name | same as asset name | string | always
asset_name | name of the asset | string | depends on asset type
client_name | client associated with this asset | string | depends on asset type
incl_list | inclusion list for this instance | array  of strings | depends on asset type
excl_list | exclusion list for this instance | array of strings | depends on asset type

The calendar array is returned as follows:

Index | Value | Type | Returned
--- | --- | --- | ---
start | start date/time epoch | int | always
start_date | start date formatted as mm/dd/yyyy | string | always
start_time | start time formatted as hh:mm:ss am/pm | string | always
recurrence | recurrence time in minutes | long | always
begin_hour | start hour (0-24)  on which backups are to be run | int | always
end_hour | end hour (0-24) on which backups are to be run | int | always


The min_max_policy array is returned as follows:

Index | Value | Type | Returned
--- | --- | --- | ---
legal_hold | the number of days backups of this instance are to be held | int | always (0 = not set)
retention_max | backups are deleted after this number of days | int | always (0 = not set)
retention_min | warn if less than this many days of backups | int | always (0 = not set)

## Examples

### Sample Request

```
GET /api/sla-policies/2/?sid=1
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
            "app_id": 40,
            "application_name": "VMware",
            "archive": false,
            "archive_retention_days": 0,
            "backup_job_id": "229b.1",
            "calendar": [
                {
                    "begin_hour": 0,
                    "end_hour": 24,
                    "recurrence": 60,
                    "start": 1496214000,
                    "start_date": "05/31/2017",
                    "start_time": "03:00:00 am"
                }
            ],
            "description": "",
            "id": "5",
            "instances": [
                {
                    "client_name": "localhost.localdomain",
                    "excl_list": [
                        "[datastore1] UEB-Restore/Unitrends_Backup_VMDK.vmdk"
                    ],
                    "id": 148,
                    "name": "UEB-Restore",
                    "primary_name": "UEB-Restore",
                    "secondary_name": "UEB-Restore"
                }
            ],
            "min_max_policy": {
                "legal_hold": 0,
                "retention_max": 0,
                "retention_min": 0
            },
            "name": "VMware",
            "replication": false,
            "retention": "None",
            "rpo_formatted": "1 Hour",
            "sid": 1,
            "system": "Lisa-HVFree",
            "type": "policy"
        },
        {
            "app_id": 1,
            "application_name": "file-level",
            "archive": false,
            "archive_retention_days": 0,
            "backup_job_id": "232e.1",
            "calendar": [
                {
                    "begin_hour": 0,
                    "end_hour": 24,
                    "recurrence": 60,
                    "start": 1490425200,
                    "start_date": "03/25/2017",
                    "start_time": "03:00:00 am"
                }
            ],
            "description": "",
            "id": "6",
            "instances": [
                {
                    "asset_name": "navgroup4",
                    "client_id": 172,
                    "id": 390,
                    "name": "navgroup4"
                }
            ],
            "min_max_policy": {
                "legal_hold": 0,
                "retention_max": 0,
                "retention_min": 0
            },
            "name": "Srv2",
            "replication": false,
            "retention": "None",
            "rpo_formatted": "1 Hour",
            "sid": 1,
            "system": "Lisa-HVFree",
            "type": "policy"
        }
    ],
    "timestamp": 1489735851
}





```