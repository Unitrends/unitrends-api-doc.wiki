# (POST)/restore/instant

## Description

Restores a backup or group of backups to the specified target and does an instant-spin up of the resulting VM.  This API works for VM-specific backup types and looks at the backup type to determine if VMware or Hyper-V IR low-level IR APIs are to be called.

## Request

### Syntax

```
POST /api/restore/instant/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
sid | On the URL, system ID for the system on which we want to start the restore | long | yes
backup_id | backup id to be restored | long | yes
target | restore target object | array | optional
- | if vmware, object with vmware specifics (1)
- | if hyperv, object with hyperv specifics (2)
address | IP address on which storage/datastore will be exposed (appliance IP) | string | always
audit | true if audit mode or false if live mode | boolean | true
poweron | true to power on VM after creation | boolean | optional; defaults to true

**(1) The VMware target object has the following fields:**

Name | Description | Type | Required
--- | --- | --- | ---
host | esx server UUID | string | yes
datastore | datastore name | string | yes
name | vm name | string | yes
group | resource pool or vapp name | string | yes, may be ""

**(2) The Hyper-V target object has the following fields:**

Name | Description | Type | Required
--- | --- | --- | ---
host | hyper-v server name | string | yes
directory | directory name | string | yes
name | vm name | string | yes
switch | switch name | string | optional, required when starting IR in instant recovery mode


## Response

### Parameters

## Examples

### Sample Request

```
POST /api/restore/instant/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
       "backup_id": 304,
       "target": {
           "host": "10.10.2.42",
           "directory": "D:/Virtual Machines/VM_2",
           "name": "test_vm_restore"
       },
       "address": "10.10.2.14",
       "audit": false
}
```

### Sample Response

Successfully started a new instant restore job, and its job id is  827:

HTTP Status: 201 (Created)

Result Object:
```
{
   "result": [
       {
           "id": "827"
       }
   ]
}

```