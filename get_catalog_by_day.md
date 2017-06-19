# (GET)/catalog/?sid={sid}&view=day

## Description

Returns the list of restorable backups and backup copies in a structured way given the view selected.  Individual instances can also be specified.

## Request

### Syntax

```
GET /api/catalog/?sid={sid}&view=day
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The following parameters may be added on the URL for additional filtering.

Name | Description | Type | Required
--- | --- | --- | ---
?sid={sid} | The system ID for the system for which we want to get backups | long | No
&iid={iid} | The instance for which we want to get backups | long | No
&cid={cid} | The client for which we want to get backups | long | No
&start_date={date} | The start date for which we want to get backups | date string | No
&end_date={date} | The end date for which we want to get backups | date string | No
&b,&a,&r | Limit the results to only include backups (the default), archives, or replicated backups | string | No


## Response

### Parameters at catalog level

Index | Value | Type | Returned
--- | --- | --- | ---
client_id | Client id associated with this backup | long | always
client_name | Client name associated with this backup | long | always
instance_id | id of instance | long | always
instance_name | Name of instance or server | string | always ("" if not defined)
database_name | Name of database or VM or virtual machine for vm types | string | always ("" if not defined)
system_name | Name of system on which this instance is associated | string | always
system_id | id of system to which this instance is associated | long | always
app_name | name of application | string | always
app_type | type of application | string | always
vmware_template | whether its a VMware template; '1' if true, "" if false or not applicable | string | always
backups | array of backup info | array | always

The backup array consists of:

Index | Value | Type | Returned
--- | --- | --- | ---
id | Backup id | long | for types with backup id 
type | Backup type formatted nicely | string | always
start_date | nicely printed backup start date | string | always
disks | disks included in backup | array | always, empty array if not present
volumes | volumes included in backup | array | always, empty if not present
replicated | the backup is replicated or not | boolean | always
status | backup status as a nicely-formatted string of "Success", "Warning", "Failure" | string | always
legal_hold | the back up is legally held or not | boolean | always
hold | number of days remaning in hold | string | always, may be empty(in case of hold forever or if legal_hold is false)
storage | the name of the storage on which the backup is located, e.g., "Internal", "Default" | string | always
id | Archive id | long | always
set_id | archive set id | long | always
success | whether or not the archive was successful | boolean | always
imported_from_archive | whether or not the archive is imported to this appliance | boolean | always
elapsed | elapsed time, formatted as a string | string | always
client_id | id of client | long | if set
instance_id | id of instance | long | if set
os_type | OS type | string | if set
app_id | application ID | long | if set
app_type | application type | string | always
instance_description | description of instance | string | if set
client_name | name of client | string | always
orig_backup_id | original Backup ID | long | always
type | Backup type formatted nicely | string | always
start_date | nicely printed backup start date | string | always
size | backup size in MB | long | always
files | number of files in the backup | long | always, 1 for app backups
compressed | whether or not the archived backup is compressed | boolean | always
encrypted | whether or not the archived backup is encrypted | boolean | always
deduplicated | whether or not the archived backup is deduplicated | boolean | always
fastseed | whether or not the archived backup was seeded to a target | boolean | always
vmware_template | whether or not the backup is of a VMware template | boolean | always
error_string | error message if the archive operation failed | string | always, "" if successful
certified | certification status of backup | long | always
local_system_id | system ID of local system | long | always
remote | whether this a remote replicated backup on the target | boolean | if replicated backup on target

Disks and Volumes return an array of information as follows:

Index | Value | Type | Returned
--- | --- | --- | ---
id | id of the disk or volume | long | always
name | name of the disk or volume | string | always
mb_size | size of the disk or volume in MB | long| always

## Examples

### Sample Request

```
GET /api/catalog/?view=day
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```

{
    "catalog": [
        {
            "day": "05/21/2015",
            "instances": [
                {
                    "app_name": "VMware",
                    "client_id": "39",
                    "client_name": "vCenter-RRC",
                    "database_name": "IsTheTopSpinning_1MB",
                    "instance_id": "93",
                    "instance_name": "localhost.immed-sbs.local|IsTheTopSpinning_1MB",
                    "system_id": "1",
                    "system_name": "Sonja204",
                    "vmware_template": "",
                    "backups": [
                        {
                            "id": 3336,
                            "type": "Full",
                            "start_date": "05/21/2015 07:08:11 am",
                            "disks": null,
                            "legal_hold": false,
                            "status": 0,
                            "replicated": false,
                            "vmware_template": false,
                            "imported_from_archive": true,
                            "storage": []
                        },
                        {
                            "success": true,
                            "is_imported": true,
                            "client_name": "vCenter-RRC",
                            "os_type_id": 20,
                            "os_type": "Linux",
                            "app_id": 40,
                            "app_name": "VMware",
                            "instance_description": "ESX Server \"localhost.immed-sbs.local\", VM \"IsTheTopSpinning_1MB\"",
                            "orig_backup_id": 2482,
                            "type": "Full",
                            "size": 8,
                            "files": 0,
                            "compressed": true,
                            "encrypted": false,
                            "deduped": false,
                            "fastseed": false,
                            "vmware_template": false,
                            "id": 43,
                            "set_id": 18,
                            "elapsed": "",
                            "start_date": "05/21/2015 06:50:31 am",
                            "archive_start_date": "05/21/2015 06:53:54 am",
                            "error_string": ""
                        }
                    ]
                },
                {
                    "app_name": "Hyper-V 2008 R2",
                    "client_id": "38",
                    "client_name": "UX-25x",
                    "database_name": "Small_Meaningless_VM",
                    "instance_id": "90",
                    "instance_name": "Small_Meaningless_VM|FE42E6C2-53DC-4E52-A755-36FD8DDDD456",
                    "system_id": "1",
                    "system_name": "Sonja204",
                    "vmware_template": "",
                    "backups": [
                        {
                            "id": 3337,
                            "type": "Full",
                            "start_date": "05/21/2015 07:10:46 am",
                            "disks": null,
                            "legal_hold": false,
                            "status": 0,
                            "replicated": false,
                            "vmware_template": false,
                            "imported_from_archive": false,
                            "storage": []
                        }
                    ]
                }
            ]
        },
        {
            "day": "05/20/2015",
            "instances": [
                {
                    "app_name": "VMware",
                    "client_id": "",
                    "client_name": "vCenter-RRC",
                    "database_name": "sd",
                    "instance_id": "",
                    "instance_name": "localhost.immed-sbs.local|sd",
                    "system_id": "1",
                    "system_name": "Sonja204",
                    "vmware_template": "",
                    "backups": [
                        {
                            "success": true,
                            "is_imported": true,
                            "client_name": "vCenter-RRC",
                            "os_type_id": 20,
                            "os_type": "Linux",
                            "app_id": 40,
                            "app_name": "VMware",
                            "instance_description": "ESX Server \"localhost.immed-sbs.local\", VM \"sd\"",
                            "orig_backup_id": 2462,
                            "type": "Full",
                            "size": 2480,
                            "files": 0,
                            "compressed": true,
                            "encrypted": false,
                            "deduped": false,
                            "fastseed": false,
                            "vmware_template": false,
                            "id": 41,
                            "set_id": 17,
                            "elapsed": "",
                            "start_date": "05/20/2015 03:55:18 pm",
                            "archive_start_date": "05/21/2015 06:47:30 am",
                            "error_string": ""
                        }
                    ]
                }
            ]
        }
    ],

}




```