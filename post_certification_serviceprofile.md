# (POST)/certification/serviceprofile

## Description

Create a new service profile for RDR certification. 

## Request

### Syntax

```
POST /api/certification/serviceprofile
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Index | Value | Type | Required
--- | --- | --- | ---
name | service profile name | string | always
rpo | rpo length | long | optional (defaults to 0)
rpo_frequency | rpo units | string | optional (defaults to "Minute")
 - | "Minute" or "Hour" |
rto | rto length | long | optional (defaults to 0)
rto_frequency | rto units | string | optional (defaults to "Minute")
 - | "Minute" or "Hour" |
is_compliance_enabled | whether compliance is enabled | boolean | optional (defaults to false)
server_id | Reference id for server | string | always
datastore_name | Name of datastore | string | always
datastore_ref | Reference id for datastore | string | always
test_network_name| Name of test network | string | always
test_network_ref| Reference id for test network | string | always
test_network_vlan | VLan for test network | string | optional
recovery_network_name| Name of recovery network | string | always
recovery_network_ref| Reference id for recovery network | string | always
recovery_network_vlan_id | vlan id for recovery network | string | optional
resource_pool_name| Name of resource pool | string | optional
resource_pool_ref| Reference id for resource pool | string | optional
compute_resource_name| Name of compute resource | string | always
compute_resource_ref| Reference id for compute resource | string | always
appliance_network | Id for the appliance's network | string | always

## Response

### Parameters

## Example


```
POST /api/certification/serviceprofile
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
    "appliance_network": "eth0",
    "compute_resource_name": "esx125.lab.virtualsharp.com",
    "compute_resource_ref": "422af038-f6b8-03c9-0c14-b74332e1a732",
    "datastore_name": "TINTRI",
    "datastore_ref": "datastore-43",
    "name": "Profile-DCA-1",
    "recovery_network_name": "VM Network",
    "recovery_network_ref": "network-34",
    "resource_pool_name": "agonzalez",
    "resource_pool_ref": "resgroup-97611",
    "rpo": 3,
    "rpo_frequency": "Hour",
    "rto": 4,
    "rto_frequency": "Minute",
    "server_id": "eb58dde7-8ef9-47b5-ab60-3a35c45b6033",
    "test_network_name": "Isolated-Network",
    "test_network_ref": "network-15865"
}


```


### Sample Response 

Successful creation of a new service profile, and its id is 4:

HTTP Status: 201 (Created)

Result Object:
```
{
    "result": {
        "id": 4
    },
    "timestamp": 1459446698
}
```