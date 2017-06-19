# (GET)/replicas/candidates

## Description

Returns the list of VMs for which replicas can be created.

## Request

### Syntax

```
GET /api/replicas/candidates/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Filters include:

Filter | Description | Type | Required
---- | ---- | ---- | ----
sid | return candidates array for specified system id only | long | always
grandClients | return grandclient vms on a target | boolean | optional, default is false
app_type | Application type indicating what kind of VMs to find | string | optional, default is VMware
vmware_host | UUID of vCenter or ESX host registered on system specified | string | Optional when grandClients is false
hyperv_host | Client ID of Hyper-V server registered on system specified | long | Optional when grandClients is false

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
system_id | system id | long | always
system_name | system name | string | always
candidates | array of VM candidates | array | always, may be empty

The candidates array is defined as follows:

Index | Value | Type | Returned
--- | --- | --- | ---
instance_id | VM's instance id | long | always
server_name | name of vmware server associated with this VM | string | always
vm_name | name of VM | string | always
parentType | type of parent object | string | if parent exists
parentKey | key of parent object | string | if parent exists
grandclient | whether it's a replicated VM | boolean | always
source_id | the system id of the source | long | only if grandclient is true
system_name | the name of the source system | string | only if grandclient is true

## Examples

### Sample Request

```
GET /api/replicas/candidates/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```

{
    "candidates": [
    {
      "instance_id": 103,
      "server_name": "10.101.208.88",
      "vm_name": "ADEXCH2013 10.101.208.39",
      "parentType": 0,
      "parentKey": "resgroup-8",
      "grandclient": false
    },
    {
      "instance_id": 181,
      "server_name": "localhost.localdomain",
      "vm_name": "AWS Connector 2.0.0",
      "parentType": 0,
      "parentKey": "ha-root-pool",
      "grandclient": false
    },
    {
      "instance_id": 202,
      "server_name": "localhost.localdomain",
      "vm_name": "AWS Connector 2.0.0_restore",
      "parentType": 1,
      "parentKey": "pool1",
      "grandclient": false
    }
    ],
    "timestamp": 1416924316
}


```