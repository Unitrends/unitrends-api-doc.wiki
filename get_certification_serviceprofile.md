# (GET)/certification/serviceprofile

## Description

Returns all service profiles from RDR

## Request

### Syntax

```
GET /api/certification/serviceprofile
GET /api/certification/serviceprofile/{id}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
/{id} | return only the service profile specified by id | GET /api/certification/serviceprofile/2

## Response

200 success

### Parameters
Index | Value | Type | Returned
--- | --- | --- | ---
id | service profile id | long | always
name | service profile name | string | always
rpo | rpo length | long | always
rpo_frequency | rpo units | string | always
 - | "Hour", "Minute"|
rto | rto length | long | always
rto_frequency | rto units | string | always
 - | "Hour", "Minute"|
is_compliance_enabled | whether compliance is enabled | boolean | always
server_id | Reference id for server | string | always
server_type | Hypervisor type | string | always
 - | "Unknown", "HyperV", or "VMware" |
datastore_name | Name of datastore | string | always
datastore_ref | Reference id for datastore | string | always
test_network_name| Name of test network | string | always
test_network_ref| Reference id for test network | string | always
test_network_vlan | VLan for test network | string | always
recovery_network_name| Name of recovery network | string | always
recovery_network_ref| Reference id for recovery network | string | always
recovery_network_vlan_id | vlan id for recovery network | string | always
resource_pool_name| Name of resource pool | string | always
resource_pool_ref| Reference id for resource pool | string | always
compute_resource_name| Name of compute resource | string | always
compute_resource_ref| Reference id for compute resource | string | always
appliance_network_id | Id for the appliance's network | string | always

## Examples

### Sample Request

```
GET /api/certification/serviceprofile
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

HTTP Status 200 (OK)


```

{
    "service_profiles": [
        {
            "appliance_network": "appNet",
            "compute_resource_name": "cnet",
            "compute_resource_ref": "cref",
            "datastore_name": "thisIsDatastore",
            "datastore_ref": "dref",
            "id": 1,
            "name": "DummyProfile1",
            "recovery_network_name": "rnet",
            "recovery_network_ref": "rref",
            "recovery_network_vlan": null,
            "resource_pool_name": null,
            "resource_pool_ref": null,
            "rpo": 0,
            "rpo_frequency": "Minute",
            "rto": 0,
            "rto_frequency": "Minute",
            "server": null,
            "server_id": "idid",
            "server_type": "Unknown",
            "test_network_name": "tnet",
            "test_network_ref": "tref",
            "test_network_vlan": null
        },
        {
            "appliance_network": "Network-3",
            "compute_resource_name": "ComputeResource",
            "compute_resource_ref": "Resource-1",
            "datastore_name": "Datastore",
            "datastore_ref": "Datastore-1",
            "id": 2,
            "name": "profile2.8",
            "recovery_network_name": "RecoveryNet",
            "recovery_network_ref": "Network-2",
            "recovery_network_vlan": null,
            "resource_pool_name": "Pool1",
            "resource_pool_ref": "Pool-1",
            "rpo": 21,
            "rpo_frequency": "Minute",
            "rto": 0,
            "rto_frequency": "Minute",
            "server": null,
            "server_id": "039af4ea-fc9f-11df-0000-00000000001a",
            "server_type": "HyperV",
            "test_network_name": "TestingNet",
            "test_network_ref": "Network-1",
            "test_network_vlan": "TestVLan"
        }
    ],
    "timestamp": 1465240043
}

```