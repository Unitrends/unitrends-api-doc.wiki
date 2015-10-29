# (POST)/restore/full

## Description

Restores a backup or group of backups to the specified target.  This API determines the type of application and will call the associated BPL API to do the restore, either bp_restore_files, bp_restore_application, or bp_rae_restore_application.

## Request

### Syntax

```
POST /api/restore/full/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
sid | On the URL, system ID for the system on which we want to start the restore | long | yes
backup_id | backup id to be restored | long | yes
client_id | restore client id | long | optional
includes | one or more comma-separate strings to include  | string | yes, may be empty
excludes | one or more comma-separated strings to exclude | string | yes, may be empty
target | restore target object | array| optional
- | if file-level, object with file-level specifics (1) |
- | if exchange, object with exchange specifics (2) |
- | if sql, object with sql specifics (3) |
- | if vmware, object with vmware specifics (4) |
- | if hyperv, object with hyperv specifics (5) |
before_cmd | name of command to run before the restore starts | string | yes, may be empty
after_cmd | name of command to run after the restore completes | string | yes, may be empty
synthesis | whether the restore is of synthesized files | boolean | required if synthesized files




** (1) The file_level target object has the following fields:**

Name | Description | Type | Required
--- | --- | --- | ---
flat | restore flat or not | boolean | true
non_destructive | whether to overwrite files or not | boolean | true
newer | whether to restore only newer files or not | boolean | true
today | whether to set date of restored files to "today" | boolean | true
unix | whether to restore with unix CRLF or not | boolean | true
directory | target directory for files | string | optional

** (2) The Exchange target object has the following fields:**

Name | Description | Type | Required
--- | --- | --- | ---
database | Exchange database name | string | yes


** (3) The SQL target object has the following fields:**

Name | Description | Type | Required
--- | --- | --- | ---
instance | sql instance name | string | yes
database | sql database name | string | yes
point_in_time | restore transactions to a point in time | boolean | optional
directory | target directory path for application | string | optional



** (4) The VMware target object has the following fields:**

Name | Description | Type | Required
--- | --- | --- | ---
host | esx server UUID | yes
datastore | datastore name | string | yes
name | vm name | string | yes
group | resource pool or vapp name | string | yes, may be blank
metadata | restore metadata for excluded disks or not | boolean | yes
template | restore as a template or not | boolean | yes


** (5) The Hyper-V target object has the following fields:**

Name | Description | Type | Required
--- | --- | --- | ---
directory | target directory path | string | optional


## Response

### Parameters

## Examples

### Sample Request

```
POST /api/restore/full/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
       "backup_id": 304,
       "target": {
           "host": "49434d53-0200-909a-2500-9a902500e3ce",
           "datastore": "datastore_2",
           "group": "10.10.2.42",
           "name": "test_vm_restore",
           "metadata": true
           "template": false
       }
}
```

### Sample Response

Successfully started a new restore job, and its job ids are 827 and 828.

HTTP Status: 201 (Created)

Result Object:
```
{
   "result": [
       {
           "id": "827, 828"
       }
   ]
}

```