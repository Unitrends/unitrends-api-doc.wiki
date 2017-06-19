# (GET)/joborders/{id}

## Description

Get the details of a joborder by its id on the system, if specified.  Joborders can be for backups, archiving, replication, and certification (RDR).  Replication joborders have no associated schedule.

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
- | certification - release 9.1 and later
client_name | if protected asset is a client, client name, otherwise empty string (not returned for Hyper-V) | string | always (may be empty, does not exist for Hyper-V)
instances | array of instance ids and names for this joborder (Hyper-V includes client name) | array | always (may be empty)
calendar | a description of the date/time and frequency of the backup(s) | array | always
calendar_str | a formatted description of the date/time and frequency of the backups | array of strings | if applicable
storage | the storage used for the backups | string | always, empty if "use default" (no storage info for certification joborders)
verify | type of verification | string | if applicable (no verify for archive or certification joborders)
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
certification_target | array of target information for certification joborders | array | always for certification
 - | instances | array | always
certication_options | array of options for certication joborders | array | always for certification joborders, disallowed for other types of joborders
- | power_on_timeout | long | always
- | service_profile_id | long | optional
- | post_custom_script | string | optional
- | post_custom_script_arguments | string | optional




The calendar object is formatted as:

Index | Value | Type | Returned
--- | --- | --- | ---
run_on | array of days on which the joborder runs | array of longs | always
- | 0 = Sunday through 6 = Saturday
schedule_run | identifies frequency of schedule | long | always
- | 0 = every week |
- | 1 = 1st week of the month |
- | 2 = 2nd week of the month (not supported) |
- | 3 = 3rd week of the month (not supported) |
- | 4 = 4th week of the month (not supported) |
- | 5 = every other week |
- | 6 - monthly on a day of the month, or |
- | -1 for the last day of the month |
start_date | formatted date on which joborder starts | string | always
start_time | formatted time on which joborder starts | string | always
end_hour | end hour for the intra-day recurrence | long | Only for certification
- | 24 = end of the day
recurrence | intra-day recurrence interval in minutes | long | if defined
- | not present if no intra-day occurrence |
- | 1-59 - every _n_ minutes in the hour |
- | 720 - every _n_ hours, up to 12 hours |
backup_type | the backup type | string | always
- | if VMware VM, "Full" means "vmware full" |
- | if client/file-level, "Full" means "master"
ical | the iCal string associated with this job | string | if applicable
- | defined for Backup and Cold Backup Copy jobs |
custom | set to true if this calendar is not recognized natively by the UI | if applicable
- | unset or false otherwise |


** The archive_profile information returned is as follows: **

Index | Value | Type | Returned
--- | --- | --- | ---
range_end | epoch timestamp for time range end | long | always
- | 0 = "Now" |
range_size| number of seconds in window prior to range_end | long | always
- | defining window of backup times to capture |
- | 0 for range_size and range_end = "Last Backups"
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



** The instance object for certification_target is formatted as: **

Index | Value | Type | Required
--- | --- | --- | ---
application_tests | tests to run on this instance | array | if defined
backup_id | | long | always
backupid_ref | | string | always
boot_order | Which step should this VM boot during | long | always
credential_id | | long | always
datastore_name | | string | always
datastore_ref | | string | always
delay |  | long | always
id | Instance id | long | always
is_failover |  | boolean | always 
power_on | The VM should be powered on during testing | boolean | always
is_wir | | boolean | always
job_id | | long | always
last_rp | | long | always
last_rt | | long | always
max_recovery_point | max snapshots kept for WIR | long | optional
memory_mb | | long | always
name | Instance name | string | always
networks | networks for this instance to use | array | if defined
num_cpu | | long | always
os_type |  | string | always
password | | string | always
recovery_network_name | | string | always
recovery_network_ref | | string | always
recovery_network_vlan | | string | always
resource_pool_name | | string | always
resource_pool_ref | | string | always
username | | string | always
vm_id | RDR's id for this vm | long | always
vm_ref | | long | always
vm_state | | string | always 

** The network object for instance is formatted as: **

Index | Value | Type | Required
--- | --- | --- | ---
dns1 | primary dns address | string | always
dns2 | secondary dns address | string | always
gateway | gateway address | string | always
id | network id for rdr system | long | always
ip_address | | string | always
name | | string | always
mask | netmask | string | always


** The application_tests object for instance is formatted as: **

Index | Value | Type | Required
--- | --- | --- | ---
app_test_id | | long | always
command | test to run | string | always
id | | long | always
is_custom | | bool | always
name | name of test | string | always
parameters | parameters to give to test | array | always
priority | test priority | long | always
timeout_min | test timeout in minutes | long | always

** The parameters object for application_tests is formatted as: **

Index | Value | Type | Required
--- | --- | --- | ---
id | | long | always
name | name of parameter | string | always
value | parameters to pass to application test | string | always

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


### Sample Request: Certification Joborder

```
GET /api/joborders/1C/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response: Certification Joborder

```

{
    "data": [
        {
            "calendar": [
                {
                    "end_hour": 17,
                    "recurrence": 30,
                    "run_on": [
                        0,
                        3,
                        6
                    ],
                    "schedule_run": 0,
                    "start_date": "01/01/2019",
                    "start_time": "01:07:00 pm"
                }
            ],
            "certification_options": {
                "post_custom_script": "customScript",
                "post_custom_script_arguments": "customArgs",
                "power_on_timeout": 2,
                "service_profile_id": 1,
                "suffix_name": "zed"
            },
            "certification_target": {
                "instances": [
                    {
                        "application_tests": [
                            {
                                "app_test_id": 1,
                                "command": "doStuff",
                                "id": 1,
                                "is_custom": true,
                                "name": "appTest1",
                                "parameters": [
                                    {
                                        "id": 1,
                                        "name": "param1",
                                        "value": "paramValue1"
                                    }
                                ],
                                "priority": 0,
                                "timeout_min": 2
                            }
                        ],
                        "backup_id": 23,
                        "backupid_ref": "backidRef23",
                        "boot_order": 0,
                        "credential_id": 1,
                        "datastore_name": null,
                        "datastore_ref": null,
                        "delay": 0,
                        "id": 21,
                        "is_failover": false,
                        "power_on": true,
                        "is_wir": true,
                        "job_id": 1,
                        "last_rp": null,
                        "last_rt": null,
                        "max_recovery_point": 20,
                        "memory_mb": 1024,
                        "name": "vm1",
                        "networks": [
                            {
                                "dns1": "8.8.8.8",
                                "dns2": "8.8.6.6",
                                "gateway": "0.0.0.1",
                                "id": 1,
                                "ip_address": "0.0.0.0",
                                "mask": "255.255.255.0",
                                "name": "NetZero"
                            }
                        ],
                        "num_cpu": 2,
                        "os_type": "linux",
                        "password": "pass1",
                        "power_on": true,
                        "recovery_network_name": null,
                        "recovery_network_ref": null,
                        "recovery_network_vlan": null,
                        "resource_pool_name": null,
                        "resource_pool_ref": null,
                        "username": "user1",
                        "vm_id": 62,
                        "vm_ref": "vmRef-1",
                        "vm_state": "None"
                    }
                ]
            },
            "id": "1c.1",
            "name": "TestJob2",
            "service_profile": {
                "appliance_network": "eth0",
                "compute_resource_name": "esx125.lab.virtualsharp.com",
                "compute_resource_ref": "422af038-f6b8-03c9-0c14-b74332e1a732",
                "datastore_name": "TINTRI",
                "datastore_ref": "datastore-43",
                "id": 1,
                "is_compliance_enabled": false,
                "name": "Profile-DCA-1",
                "recovery_network_name": "VM Network",
                "recovery_network_ref": "network-34",
                "recovery_network_vlan": null,
                "resource_pool_name": "agonzalez",
                "resource_pool_ref": "resgroup-97611",
                "rpo": 3,
                "rpo_frequency": "Hour",
                "rto": 4,
                "rto_frequency": "Minute",
                "server": null,
                "server_id": "eb58dde7-8ef9-47b5-ab60-3a35c45b6033",
                "server_type": "Unknown",
                "test_network_name": "Isolated-Network",
                "test_network_ref": "network-15865",
                "test_network_vlan": null
            },
            "sid": 1,
            "status": "Normal",
            "type": "certification"
        }
    ],
    "timestamp": 1465313828
}

```