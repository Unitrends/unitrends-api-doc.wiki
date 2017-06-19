# (GET)/reports/backup/policies

## Description

The report returns the protection details for all protected assets in the selected date range, including the name of the Backup and Backup Copy Jobs, retention settings, and inclusion and exclusion lists.

## Request

### Syntax

```
GET /api/reports/backup/policies/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

None.

### Response

200 success

#### Parameters

This API returns the protected asset policy information for each system.  Each policy object returns the following data:

Index | Value | Type | Returned
--- | --- | --- | ---
id | id of instance (protected asset)| int | always
name | name of the protected asset | string | always
client_id | id of the client for this instance | int | always
client_name | name of the client for this instance | string | always
app_name | name of the application for this instance | string | always
backup_job_name | name of the backup job protecting the asset | string | always
archive_job_name | name of the archive job protecting the asset | string | always, may be ""
replication_job_name | name of the replication job protecting the asset | string | always, may be ""
policy_name | name of the SLA Policy associated with this job | string | always, may be null
types | comma-separated list of backup types protected by the jobs | string | always
system_name | name of system | string | always
details | array of drill-down protection information  |  array | always

The details information is defined as follows:

Index | Value | Type | Returned
--- | --- | --- | ---
backup_job_description | The description of the job | string | always
calendar_str | the formatted calendar string associated with the job | string | always
includes | an array of inclusion strings for this asset | array of strings | always, may be empty
excludes | an array of exclusion strings for this asset | array of strings | always, may be empty
legal_hold | number of days backups are to be held for this asset | long | always, may be 0 (not set)
retention_max | delete backups if they are older than this number of days | long | always, may be 0 (not set)
retention_min | warn if fewer than this number of days of retention is available | long | always, may be 0 (not set)


### Example

#### Sample Request

```
GET /api/reports/backup/policies
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```
{
    "count": 2,
    "total": 2,
    "data": [
        {
            "app_name": "Hyper-V",
            "archive_job_name": "",
            "backup_job_name": "Legacy-Compatibility",
            "client_name": "hyper-v-2012",
            "details": {
                "backup_job_description": "Legacy-Compatibility",
                "calendar_str": [
                    "Full: Every other Sun at 3:00 am",
                    "Incremental: Mon-Sat at 3:00 am",
                    "Incremental: Sun,Sat at 3:00 am"
                ],
                "client_id": 39,
                "client_name": "hyper-v-2012",
                "excludes": [],
                "id": 56,
                "includes": [],
                "job_name": "Legacy-Compatibility",
                "legal_hold": 0,
                "name": "Host Component (AzMan Security Database for Hyper-V)",
                "retention_max": 0,
                "retention_min": 6,
                "types": "Full,Incremental,Incremental"
            },
            "id": 56,
            "name": "Host Component (AzMan Security Database for Hyper-V)",
            "policy_name": null,
            "primary_name": "Host Component (AzMan Security Database for Hyper-V)",
            "replication_job_name": "Hot Backup Copy to xGrok",
            "system_name": "Lisa-HVFree",
            "types": "Full,Incremental,Incremental"
        },
        {
            "app_name": "file-level",
            "archive_job_name": "",
            "backup_job_name": "NAS-Backup-Job",
            "client_id": 167,
            "client_name": "samba-NAS-RRC",
            "details": {
                "backup_job_description": "NAS-Backup-Job",
                "calendar_str": [
                    "Full: Sun at 3:00 am",
                    "Differential: Mon-Sat at 3:00 am"
                ],
                "client_id": 167,
                "client_name": "samba-NAS-RRC",
                "excludes": [],
                "id": 380,
                "includes": [],
                "job_name": "NAS-Backup-Job",
                "legal_hold": 0,
                "name": "samba-NAS-RRC",
                "retention_max": 0,
                "retention_min": 0,
                "types": "Full,Differential"
            },
            "id": 380,
            "name": "samba-NAS-RRC",
            "policy_name": null,
            "replication_job_name": "",
            "system_name": "Lisa-HVFree",
            "types": "Full,Differential"
        }
    ]
}


```