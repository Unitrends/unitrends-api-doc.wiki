# (POST)/joborders

## Description

Create a new joborder.  Joborders can be for backups, archiving, and replication.  Only one replication joborder exists per system and it has no associated schedule.

## Request

### Syntax

```
POST /api/joborders/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Index | Value | Type | Required
--- | --- | --- | ---
name | joborder name | string | always
type | joborder type | string | always
- | one of backup, archive, replication
- | certification - in 3Q2015
client_id | client ID | long | one of this or instances are required
instances | array of instance ids for this joborder | array | one of this or clients are required
calendar | a description of the date/time and frequency of the jobs | array | always
storage | the storage used for the backups | string | optional will use "Internal" (default) storage
- | or backup copies (archiving) | string | not optional for backup copy joborders
verify | type of verification | string | optional (default is "inline")
- | none |
- | inline |
excl_list | List of filenames/patterns to exclude | array of strings | optional (disallowed for BareMetal)
metanames | List of special exclusion keywords | array of strings | optional (disallowed for BareMetal)
incl_list | List of filenames/patterns to include | array of strings | optional (required for selective, disallowed for other types)
email_report | include in periodic email report | boolean | always
failure_report | include in periodic failure report | boolean | always
legal_hold_backups | backups from this job are to be legally held | boolean | always
email_addresses | array of email address to which the reports should be sent, in addition to system-level emails | array of strings | always, may be empty (not supported)
purge | purge older sets on target storage if space needed | boolean| optional (default: false)
- | backup copy/archives to target storage joborders only | -
append | append to target storage | boolean | optional (default: true)
- | backup copy/archives to target storage joborders only | -
encrypt | encrypt backup copies if not previously encrypted | boolean | optional (default: false)
- | backup copy/archives to target storage joborders only | -
retention_days | do not overwrite this set for the specified number of days | long | optional (default: 0)
- | backup copy/archives to target storage joborders only | -
types | array of backup types to copy/archive | array of strings | required
include_new | include newly discovered assets in this job | boolean | optional
- | applies to application backup jobs only |
- | supported for Exchange, SQL, Hyper-V, Oracle, and SharePoint backup jobs |



The calendar object is formatted as:

Index | Value | Type | Required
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
recurrence | intra-day recurrence interval in minutes | long | optional
- | not present if no intra-day occurrence |
- | 1-59 - every _n_ minutes in the hour |
- | 720 - every _n_ hours, up to 12 hours |
end_hour | end hour for the intra-day recurrence | long | optional
- | if provided, the last hour of the recurrence of a job in a day |
- | defaults to hour 24 (end of the day)
backup_type | the backup type | string | always
- | if VMware VM, "Full" means "vmware full" |
- | if client/file-level, "Full" means "master"


## Response

### Parameters

## Example

```
POST /api/joborders/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
        "name": "Acme's VM schedule",
        "type": "Backup",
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
                 "recurrence": 30,
                 "end_hour": 24
             }
         ],
         "storage": "Internal",
         "instances": [ 3, 34 ],
          "verify": "inline",
          "email_report": true,
          "failure_report": true,
          "legal_hold_backups": false,
          "email_addresses": "maybe-not-supported@acme.com"
}

```

### Sample Response: Backup Joborder

Successful creation of a new joborder, and its id is 3:

HTTP Status: 201 (Created)

Result Object:
```
{
   "result": [
       {
           "id": 3b
       }
   ]
}

```