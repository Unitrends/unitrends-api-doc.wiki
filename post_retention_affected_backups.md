# (POST)/retention/affected-backups

## Description

Lists the backups that might get deleted if GFS retention policies are applied to protected assets

## Request

### Syntax

```
POST /api/retention/affected-backups
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
retention | retention settings array | array | always
sid | system ID | int | optional
 
Retention array includes:

Name | Description | Type | Required
--- | --- | --- | ---
instance_id | instance ID | int | always
policy_id | policy ID | int | always

## Response Parameters

An array of affected backups, 'backups' is returned which contains:

Name | Description | Type | Required
--- | --- | --- | ---
id | Backup ID | long | always
instance_id | Instance ID | long | always
client_id | Client ID | long | always
client_name | Client name | string | always
type | Backup Type | string | always
start_time | Start time of backup | string | always
database_name | Name of database for mssql backup types or database/storage group name for exchange backup types or virtual machine for vm types | string | for mssql, exchange, vm types
vm_name | Name of virtual machine for vm types | string | for vm types
server_name | Name of VMware vCenter or ESX server for vm types | string | for VMware vm types
replicated | Whether the backup is replicated or not | boolean | always


## Examples

### Sample Request

```
POST /api/retention/affected-backups
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```
```
{
   "retention":[
        {
            "instance_id":40,
            "policy_id":3
        },
        {
            "instance_id":39,    
            "policy_id":1
        }
    ]
}
```

### Sample Response
```
"backups": [
    {
      "id": 66,
      "instance_id": 32,
      "client_id": 2,
      "client_name": "vCenter-RRC",
      "type": "Full",
      "start_time": "03\\/26\\/2015 03:07:05 pm",
      "database_name": "IsTheTopSpinning_1MB",
      "vm_name": "IsTheTopSpinning_1MB",
      "server_name": "localhost.immed-sbs.local",
      "replicated": false
    },
    {
      "id": 82,
      "instance_id": 32,
      "client_id": 2,
      "client_name": "vCenter-RRC",
      "type": "Incremental",
      "start_time": "03\\/27\\/2015 03:01:08 am",
      "database_name": "IsTheTopSpinning_1MB",
      "vm_name": "IsTheTopSpinning_1MB",
      "server_name": "localhost.immed-sbs.local",
      "replicated": false
    }
]
```