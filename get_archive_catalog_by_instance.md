# (GET)/archive/catalog/?sid={sid}&view=instance

## Description

Returns the list of restorable archives in a structured way given the view selected.  Individual instances can also be specified.

## Request

### Syntax

```
GET /api/archivecatalog/?sid={sid}&view=instance
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The following parameters may be added on the URL for additional filtering.

Name | Description | Type | Required
--- | --- | --- | ---
?sid={sid} | The system ID for the system for which we want to get archives| long | No
&iid={iid} | The instance for which we want to get archives| long | No
&cid={cid} | The client for which we want to get archives| long | No
&start_date={date} | The start date for which we want to get archives, based on date archived | date string | No
&end_date={date} | The end date for which we want to get archives, based on date archived | date string | No
&start_backup_date={date} | The start date for which we want to get archives, based on backup date | date string | No
&end_backup_date={date} | The end date for which we want to get archives, based on backup date | date string | No
&grandclient={true/false} | Return archives of replicated backups or not (default false) | boolean | No

## Response

### Parameters at catalog level

Index | Value | Type | Returned
--- | --- | --- | ---
client_id | Client id associated with this archive| long | always
client_name | Client name associated with this archive| long | always
instance_id | id of instance | long | always
instance_name | Name of instance or server | string | always ("" if not defined)
database_name | Name of database or VM or virtual machine for vm types | string | always ("" if not defined)
system_name | Name of system on which this instance is associated | string | always
system_id | id of system to which this instance is associated | long | always
app_name | name of application | string | always
grandclient | client is a replicated or direct client | boolean | always
archives | array of archive info | array | always

The archives array consists of:

Index | Value | Type | Returned
--- | --- | --- | ---
id | Archive id | long | always
set_id | archive set id | long | always
success | whether or not the archive was successful | boolean | always
is_imported | whether or not the archive is imported to this appliance | boolean | always
elapsed | elapsed time, formatted as a string | string | always
client_id | id of client | long | if set
instance_id | id of instance | long | if set
os_type | OS type | string | if set
app_id | application ID | long | if set
app_name | application name | string | if set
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
vmware_template | whether or not the archived backup is of a VMware template | boolean | always
error_string | error message if the archive operation failed | string | always, "" if successful


## Examples

### Sample Request

```
GET /api/archive/catalog/?view=instance
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```

{
    "catalog": [
        {
            "client_name": "vCenter-RRC",
            "instance_description": "esx: vCenter-lmc, VM: win-32",
            "system_name": "CentOS6-UEB",
            "system_id": 1,
            "client_id": 4,
            "grandclient": false,
            "instance_id": 402,
            "app_name": "VMware",
            "archives": [
                {
                    "id": 66,
                    "type": "Full",
                    "storage": "eSata",
                }
            ]
        }
    ]
}



```