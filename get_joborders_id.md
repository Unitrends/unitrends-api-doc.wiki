# (GET)/joborders/{id}

## Description

Get the details of a joborder by its id on the system, if specified.  Joborders can be for backups, archiving, and replication.  Replication joborders have no associated schedule.

## Request

### Syntax

```
GET /api/joborders/{id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Required
--- | --- | :---:
id| The joborder ID for which we want to get information | Yes

## Response


### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
id | joborder id | string| always
name | joborder name | string | always
type | joborder type | string | always
- | one of backup, archive, replication
- | restore, ir, flr - not in release 1
client_name | if protected asset is a client, client name, otherwise empty string (not returned for Hyper-V) | string | always (may be empty, does not exist for Hyper-V)
instances | array of instance ids and names for this joborder (Hyper-V includes client name) | array | always (may be empty)
calendar | a description of the date/time and frequency of the backup(s) | array | always
storage | the storage used for the backups | string | always, empty if "use default"
verify | type of verification | string | if applicable (no verify for archive joborders)
- | none |
- | inline |
email_report | include in periodic email report | boolean | always
failure_report | include in periodic failure report | boolean | always
description | text description associated with the job | string | always, may be ""
options | array of information specific to archive jobs | array | always
types | array of backup types being copied/archived specific to archive jobs | array of strings | always
legal_hold_backups | backups from this job are to be legally held | boolean | always
- | In release 1, this functionality is **not** supported | -
email_addresses | array of email address to which the reports should be sent, | array of strings | always, may be empty
- | specific for this job, in addition to the system-wide email addresses | -
- | In release 1, this functionality is **not** supported | -



The calendar object is formatted as:

Index | Value | Type | Returned
--- | --- | --- | ---
run_on | array of days on which the joborder runs | array of longs | always
- | 0 = Sunday through 6 = Saturday
schedule_run | identifies frequency of schedule | long | always
- | 0 = every week |
- | 1 = 1st week of the month |
- | 2 = 2nd week of the month |
- | 3 = 3rd week of the month |
- | 4 = 4th week of the month |
start_date | formatted date on which joborder starts | string | always
start_time | formatted time on which joborder starts | string | always
recurrence | intra-day recurrence interval in minutes | long | if defined
- | not present if no intra-day occurrence |
- | 1-59 - every _n_ minutes in the hour |
- | 720 - every _n_ hours, up to 12 hours |
backup_type | the backup type | string | always
- | if VMware VM, "Full" means "vmware full" |
- | if client/file-level, "Full" means "master"


** The archive_profile information returned is as follows: **

Index | Value | Type | Returned
--- | --- | --- | ---
range_type | range for archive, either last backups or last days | long | yes
- | 0 = "Last Backups" |
- | 1 = "Last Days" |
range_days | if range type is 1, last _n_ days of backups | long | for range_type of 1
- | if range type is 0, this value is not applicable
target | name of target archive media | string | always
target_slots | slots for tape autochanger | string | only for changers
- | Not supported in Release 1 |
localdirs | name of paths for local directory archiving | array of strings | if defined
- | not supported in Release 1 |
types | array of types to archive | array of strings | always
append | append to archive media | boolean | always
purge | if append is true and no retention, purge existing archives if space needed | boolean | always
compress | whether or not to compress archives if not already compressed | boolean | always
encrypt | whether or not to encrypted archives if not already encrypted | boolean | always
deduplicate | whether or not to deduplicate archives if not already deduplicated | boolean | always
retention_days | days to enforce media retention and avoid accidental overwrite | long | always (defaults to 0)



## Examples

### Sample Request: Backup Joborder

```
GET /api/joborders/13B/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response: Backup Joborder

```
{
    "data": [
        {
            "id": "13B",
            "sid": 1,
            "name": "Acme's VM schedule",
            "type": "Backup",
            "calendar_str": [
                "Mon-Fri at 8:00pm"
            ],
            "calendar": [
                {
                    "run_on": [
                            5
                    ],
                    "schedule_run": 0,
                    "start_date": "09/07/2014",
                    "start_time": "20:00",
                    "backup_type": "Full"
                },
                {
                    "run_on": [
                            1,
                            2,
                            3,
                            4
                            6,
                    ],
                    "schedule_run": 0,
                    "start_date": "09/07/2014",
                    "start_time": "20:00",
                    "backup_type": "Incremental",
                    "recurrence": 30
                }
            ],
            "storage": "Internal",
            "instances": [
                {
                     "id": 3,
                     "name": "mywin32",
                },
                {
                     "id": 34,
                     "name": "mylinux",
                }
            ],
            "verify": "inline",
            "email_report": true,
            "failure_report": true,
            "legal_hold_backups": false,
            "email_addresses": ""
        }
    ],
    "timestamp": 1406458690
}


```



### Sample Request: Archive Joborder

```
GET /api/joborders/4A/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response: Archive Joborder

```
{
    "data": [
        {
            "id": "4A",
            "sid": 1,
            "name": "My Archive schedule",
            "type": "Archive",
            "calendar_str": [
                "Mon-Fri at 10:00pm"
            ],
            "instances": [
                {
                     "id": 3,
                     "name": "mywin32"
                },
                {
                     "id": 34,
                     "name": "mylinux"
                }
            ],
            "clients": [
                {
                     "id": 5,
                     "name": "wkstation-win"
                 }
            ],
            "email_report": true,
            "calendar": [
                {
                    "type": "archive",
                    "run_on": [
                            1,
                            3,
                            5
                    ],
                    "schedule_run": 0,
                    "start_date": "09/07/2014",
                    "start_time": "22:00"
                }
            ],
            "archive_profile" : [
                "target": "esata",
                "range_type": 0
                "backup_types": [
                    "full", "incremental",
                ],
                "append": true,
                "purge": true,
                "compress": true,
                "encrypt": false,
                "deduplicate": false,
                "retention_days": 0
        ],
    ],
    "timestamp": 1406458690
}


```


### Sample Request: Replication Joborder

```
GET /api/joborders/0R/?sid=3
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response: Replication Joborder

```
{
    "data": [
        {
            "id": "0R",
            "sid": 1,
            "name": "My big replication Job",
            "type": "Replication",
            "instances": [
                {
                     "id": 3,
                     "name": "mywin32",
                },
                {
                     "id": 34,
                     "name": "mylinux",
                }
            ],
            "email_report": true,
            "email_addresses": ""
        }
    ],
    "timestamp": 1406458690
}


```

