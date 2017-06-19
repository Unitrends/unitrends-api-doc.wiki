# (POST)/joborders

## Description

Create a new joborder.  Joborders can be for backups, archiving, replication, and certification (RDR).  Only one replication joborder exists per system and it has no associated schedule.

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
- | certification - in release 9.1 and later
client_id | client ID | long | one of this or instances are required
instances | array of instance ids for this joborder | array | one of this or clients are required
calendar | a description of the date/time and frequency of the jobs | array | always (disallowed for on-demand certification joborders)
storage | the storage used for the backups | string | optional will use "Internal" (default) storage (not returned for certification joborders)
- | or backup copies (archiving) | string | not optional for backup copy joborders
verify | type of verification | string | optional (default is "inline") (not returned for certification joborders)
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
types | array of backup types to copy/archive | array of strings | required for archive joborders
include_new | include newly discovered assets in this job | boolean | optional
- | applies to application backup jobs only |
- | supported for Exchange, SQL, Hyper-V, Oracle, and SharePoint backup jobs |
certification_target | array of target information for certification joborders | array | required for certification joborders, disallowed for other types of joborders
- | instances | array | required
certification_options | array of options for certification joborders | array | required for certification joborders, disallowed for other types of joborders
- | power_on_timeout | long | required
- | service_profile_id | long | required
- | post_custom_script | string | optional
- | post_custom_script_arguments | string | optional
- | suffix_name | string | optional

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

The instance object for certification_target is formatted as:

Index | Value | Type | Required
--- | --- | --- | ---
id | Instance id | long | required
application_tests | tests to run on this instance | array | optional
backup_id | | long | optional
backupid_ref | | string | optional 
boot_order | Which step should this VM boot during | long | optional (default: 0)
credential_id | | long | optional
delay |  | long | optional
is_failover |  | boolean | optional (default: false)
is_wir | | boolean | optional (default: false)
max_recovery_point | max snapshots kept for WIR | long | optional
memory_mb | amount of memory (in mb) | long | optional (defaults to amount of memory from last backup)
name | Instance name | string | required
num_cpu | number of cpus | long | optional (defaults to number of cpus from last backup)
networks | networks for this instance to use | array | optional 
os_type | OS family | string | required
power_on | The VM should be powered on during testing | boolean | optional (default: true)
password | instance password | string | optional
recovery_network_name | | string | optional
recovery_network_ref | | string | optional
recovery_network_vlan | | string | optional
resource_pool_name | | string | optional
resource_pool_ref | | string | optional
username | instance username | string | optional
vm_ref | | long | required if VM is physical

The network object for instance is formatted as:

Index | Value | Type | Required
--- | --- | --- | ---
dns1 | primary dns address | string | optional
dns2 | secondary dns address | string | optional
gateway | gateway address | string | optional
ip_address | | string | optional
name | | string | optional
mask | netmask | string | optional

The application_tests object for instance is formatted as:

Index | Value | Type | Required
--- | --- | --- | ---
command | test to run | string | optional
is_custom | | bool | optional (default: false)
name | name of test | string | optional
parameters | parameters to give to test | array | optional
priority | test priority | long | optional (default: 0)
timeout_min | test timeout in minutes | long | optional (default: 0)

The parameters object for application_tests is formatted as:

Index | Value | Type | Required
--- | --- | --- | ---
name | name of parameter | string | optional
value | parameters to pass to application test | string | optional

## Response

### Parameters

## Example

### Sample Request: Backup Joborder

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
           "id": 3b.1
       }
   ]
}

```


### Sample Request: Certification Joborder

```
POST /api/joborders/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
        "name": "Certification job Gayatri",
        "type": "Certification",
        "calendar": [
            {
                "run_on": [
                        1,
                        2,
                        3,
                        4,
                        6
                 ],
                 "schedule_run": 0,
                 "start_date": "09/07/2014",
                 "start_time": "20:00",
                 "backup_type": "Incremental",
                 "recurrence": 30,
                 "end_hour": 24
             }
         ],
         
        "certification_options": {
            "max_recovery_point":20,
            "power_on_timeout": "4",
            "post_custom_script": "ping",
            "post_custom_script_arguments": "8.8.8.8",
            "service_profile_id":3,
            "suffix_name":"zed"
        },
        "certification_target":
        {
            "instances": [
                {
                    "id": 20,
                    "name": "CentOS-6-amit02",
                    "os_type": "linux",
                    "num_cpu":2,
                    "memory_mb":2048,
                    "credential_id": 2,
                    "application_tests": [
                        {
                            "command": "ping",
                            "is_custom": true,
                            "name": "check ping",
                            "parameters": [
                                {
                                    "name": "ip",
                                    "value": "8.8.8.8"
                                }
                            ],
                            "priority": 0,
                            "timeout_min": 5
                        }
                    ],
                    "networks": [
                        {
                            "dns1": "8.8.8.8",
                            "dns2": "8.8.8.0",
                            "gateway": "192.168.1.1",
                            "ip_address": "192.168.20.20",
                            "name":"Network-1",
                            "mask": "255.255.0.0"
                        }
                    ]
                },
                {
                    "id": 21,
                    "name": "CentOS-6-amit03",
                    "os_type": "linux"
                }
            ]
        }
}

```

### Sample Response: Certification Joborder

Successful creation of a new joborder, and its id is 7:

HTTP Status: 201 (Created)

Result Object:
```
{
    "result": [
        {
            "id": "7c.1"
        }
    ],
    "timestamp": 1456262017
}


```