# (GET)/catalog/backups/?sid={sid}&view=instance

## Description

Returns the list of restorable backups in a structured way given the view selected.

## Request

### Syntax

```
GET /api/catalog/backups?sid={sid}&view=instance
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The following parameters may be added on the URL for additional filtering.

Name | Description | Type | Required
--- | --- | --- | ---
?sid={sid} | The system ID for the system for which we want to get backups | long | No
&start_date={date} | The start date for which we want to get backups | date string | No
&end_date={date} | The end date for which we want to get backups | date string | No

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
grandclient | client is a replicated or direct client | boolean | always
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
storage | the name of the storage on which the backup is located, e.g., "Internal", "Default" | string | always
hold | number of days remaining that the backup is on hold, e.g., "5 days remaining", "1 day remaining" | string | always, may be ""
size | size of backup in MB, e.g., "22 MB" | string | always
app_name | type of application that the backup resides on ('Physical Server' for agent based backups) | string | always
vmware_template | whether the backup is of a VMware template | boolean | always
certified | certification status of backup | long | always

Disks and Volumes return an array of information as follows:

Index | Value | Type | Returned
--- | --- | --- | ---
id | id of the disk or volume | long | always
name | name of the disk or volume | string | always
mb_size | size of the disk or volume in MB  | long | always

## Examples

### Sample Request

```
GET /api/catalog/backups/?view=instance
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```

{
    "catalog": [
        {
            "app_name": "Exchange 2010",
            "app_type": "Exchange",
            "backups": [
                {
                    "app_id": 4,
                    "app_type": "Exchange",
                    "disks": null,
                    "encrypted": false,
                    "hold": "",
                    "id": 9591,
                    "imported_from_archive": false,
                    "legal_hold": false,
                    "local_system_id": 1,
                    "replicated": false,
                    "size": 17,
                    "start_date": "10/19/2015 05:06:02 am",
                    "status": 0,
                    "storage": "Internal",
                    "synth_capable": false,
                    "type": "Full",
                    "vmware_template": false,
                    "certified": 1
                }
            ],
            "client_id": "47",
            "client_name": "Win2008Exch2010",
            "database_name": "Mailbox Database 0777570638",
            "instance_id": "310",
            "instance_name": "Mailbox Database 0777570638",
            "system_id": "1",
            "system_name": "myUEB11",
            "vmware_template": ""
        },
        {
            "app_name": "file-level",
            "app_type": "Physical Server",
            "backups": [
                {
                    "app_id": null,
                    "app_type": "Physical Server",
                    "disks": null,
                    "encrypted": false,
                    "hold": "",
                    "id": 9556,
                    "imported_from_archive": false,
                    "legal_hold": false,
                    "local_system_id": 1,
                    "replicated": false,
                    "size": 0,
                    "start_date": "10/18/2015 05:36:29 am",
                    "status": 2,
                    "storage": "Internal",
                    "synth_capable": false,
                    "type": "Full",
                    "vmware_template": false,
                    "certified": 0
                }
            ],
            "client_id": "46",
            "client_name": "aix",
            "database_name": "aix",
            "instance_id": "",
            "instance_name": "aix",
            "system_id": "1",
            "system_name": "myUEB11",
            "vmware_template": ""
        }
 
}

```