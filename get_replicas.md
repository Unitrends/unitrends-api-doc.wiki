# (GET)/replicas

## Description

Gets the information of replicas - just VMware currently

## Request

### Syntax

```
GET /api/replicas/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
?sid={sid} | return only the replicas on system id {sid} | GET /api/replicas/?sid=1

## Response

200 success

### Parameters

Returns 'data' array which includes:

Index | Value | Type | Returned
--- | --- | --- | ---
replica_id | replica id for the session | int | always
instance_id | instance ID of the original VM | int | always
replica_name | name of the replica VM | string | always
vm_guid | GUID of the replica VM | string | always
mode | mode of the replica | string | always
- | "create" |
- | "new" |
- | "restore" |
- | "idle" |
- | "audit" |
- | "live" |
- | "halted" |
- | "destroy" |
pending_state | pending state of VM | string | if defined
valid | whether auto-restores are allowed | boolean | always
disabled | user modifiable setting to disable/resume auto-restores | boolean | if disabled
live_time | time when VM was first put in live mode | string | if VM was live
grandclient | whether the VM from which the was replica created is a grandclient | boolean | always
system_id | source system ID | long | if "grandclient" is true
system_name | source system name | string | if "grandclient" is true
hypervisor_type | type of hypervisor hosting the replica, "VMware host" | string | always
server_name | name of hypervisor hosting the replica | string | always

## Example

### Sample Request

```
GET /api/replicas
GET /api/replicas/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

```
{
    "data": [
        {
            "mode": "audit",
            "server_name": "vCenter-lmc",
            "hypervisor_type": "VMware host",
            "replica_id": 34,
            "instance_id" : 104,
            "replica_name": "BoltVTA",
            "valid": true,
            "vm_guid": "422ae741-9e05-57ab-0aa6-b06a54bdf513",
            "grandclient": false
        }
    ],
    "timestamp": 1416919956
}



```