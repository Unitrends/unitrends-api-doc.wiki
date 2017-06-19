# (GET)/assets/protected?sid={sid}

## Description

Returns the list of assets that are protected (i.e. assets that have a restorable backup)

## Request

### Syntax

```
GET /api/assets/protected/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The following parameters may be added on the URL for additional filtering.

Name | Description | Type | Required
--- | --- | --- | ---
?sid={sid} | The system ID for the system for which we want to get assets | long | No
&type | comma separated list of asset types (vmware, hyperv, etc.) - return only the assets of the specified type | string | No
&grandclient | include non-managed replicating systems | bool | no (defaults to false)

## Response

### Parameters

## Examples

### Sample Request

```
GET /api/assets/protected/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```



{
    "data": [
        {
            "guid": "FE42E6C2-53DC-4E52-A755-36FD8DDDD456",
            "instance_id": 77,
            "source_id": 1,
            "source_name": "source",
            "vm_name": "Small_Meaningless_VM"
        },
        {
            "guest_os": "CentOS 4/5/6 (64-bit)",
            "instance_id": 71,
            "server_name": "dev-cloud-02.unitrends.com",
            "source_id": 1,
            "source_name": "source",
            "vm_name": "Archie-Source"
        }
    ],
    "timestamp": 1460076360
}
```