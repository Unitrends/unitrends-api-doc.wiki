# (PUT)/certification/serviceprofile

## Description

Edit a service profile for RDR certification. 

## Request

### Syntax

```
PUT /api/certification/serviceprofile/{id}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Index | Value | Type | Required
--- | --- | --- | ---
name | service profile name | string | optional
rpo | rpo length | long | optional
rpo_frequency | rpo units | string | optional
 - | "Minute" or "Hour" |
rto | rto length | long | optional
rto_frequency | rto units | string | optional
 - | "Minute" or "Hour" |
is_compliance_enabled | whether compliance is enabled | boolean | optional
server_id | Reference id for server | string | optional
server_type | server type | string | optional
 - | "VMware" or "HyperV" |
datastore_name | Name of datastore | string | optional
datastore_ref | Reference id for datastore | string | optional
test_network_name| Name of test network | string | optional
test_network_ref| Reference id for test network | string | optional
test_network_vlan | vlan for test network | string | optional
recovery_network_name| Name of recovery network | string | optional
recovery_network_ref| Reference id for recovery network | string | optional
recovery_network_vlan_id | vlan id for recovery network | string | optional
resource_pool_name| Name of resource pool | string | optional
resource_pool_ref| Reference id for resource pool | string | optional
compute_resource_name| Name of compute resource | string | optional
compute_resource_ref| Reference id for compute resource | string | optional
appliance_network | Id for the appliance's network | string | optional

## Response

### Parameters

## Example


```
PUT /api/certification/serviceprofile
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
    "datastore_name":"store 1",
    "rpo":3
}


```


### Sample Response 

Successful edit of service profile:

HTTP Status: 200 (OK)

Failed service profile modification will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)