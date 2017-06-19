# (PUT)/joborders/{id}

## Description

Modify a joborder by its id.  Joborders can be for backups, archiving, replication, and certification (RDR).  We have one replication joborder for a system and it has no associated schedule.

## Request

### Syntax

```
PUT /api/joborders/{id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Index | Value | Type | Required
--- | --- | --- | ---
name | joborder name | string | optional
instances | array of instance ids and names for this joborder | array | optional
calendar | a description of the date/time and frequency of the backup(s) | array | optional (empty array will transition a certification joborder to an on-demand certification joborder)
storage | the storage used for the backups | string | optional (not included for certification joborders)
verify | type of verification | string | optional (not included for certification joborders)
- | none |
- | inline |
excl_list | List of filenames/patterns to exclude | array of strings | optional (empty array will remove existing list)
metanames | List of special exclusion keywords | array of strings | optional (empty array will remove existing list)
incl_list | List of filenames/patterns to include | array of strings | optional (required for selective, disallowed for other types, empty array will remove existing list)
email_report | include in periodic email report | boolean | optional
failure_report | include in periodic failure report | boolean | optional
legal_hold_backups | backups from this job are to be legally held | boolean | optional
email_addresses | array of email address to which the reports should be sent, in addition to system-level emails | array of strings | always, may be empty (not supported)
purge | purge older sets on target storage if space needed | boolean| optional (default: false)
- | backup copy/archives to target storage joborders only | -
append | append to target storage | boolean | optional (default: true)
- | backup copy/archives to target storage joborders only | -
encrypt | encrypt backup copies if not previously encrypted | boolean | optional (default: false)
- | backup copy/archives to target storage joborders only | -
retention_days | do not overwrite this set for the specified number of days | long | optional (default: 0)
- | backup copy/archives to target storage joborders only | -
include_new | include newly discovered assets in this job | boolean | optional (default: false)
- | applies to application backup jobs only |
- | supported for Exchange, SQL, Hyper-V, Oracle, and SharePoint backup jobs |
recovery_network | the RDR recovery network for certification joborders | string | required for certification joborders, disallowed for other types of joborders
test_network | the RDR recovery network for certification joborders | string | required for certification joborders, disallowed for other types of joborders
certication_options | array of options for certication joborders | array | required for certification joborders, disallowed for other types of joborders
- | power_on | boolean | optional
- | boot | boolean | optional



The calendar object is formatted as:

Index | Value | Type | Required
--- | --- | --- | ---
run_on | array of days on which the joborder runs | array of longs | optional
- | 0 = Sunday through 6 = Saturday
schedule_run | identifies frequency of schedule | long | optional
- | 0 = every week |
- | 1 = 1st week of the month |
- | 2 = 2nd week of the month |
- | 3 = 3rd week of the month |
- | 4 = 4th week of the month |
start_date | formatted date on which joborder starts | string | optional
start_time | formatted time on which joborder starts | string | optional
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
PUT /api/joborders/34b/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
        "name": "Acme's new VM schedule",
        "calendar": [
            {
                "run_on": [ 4,5 ],
                "schedule_run": 0,
                "start_date": "09/07/2014",
                "start_time": "20:00",
                "backup_type": "Full"
            }
         ],
         "storage": "Internal",
         "instances": [ 3, 34, 378 ],
}

```

### Sample Response: Joborder

Successful modification of joborder 34b.

HTTP Status: 200 (OK)

Failed joborder modification will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)