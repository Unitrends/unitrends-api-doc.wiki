# (GET)/credentials/vmware

## Description

Returns VMware credentials for the local system.

## Request

### Syntax

```
GET /api/credentials/vmware/?uuid={uuid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Required filter:

Filter | Description | Example
---- | ---- | ----
$uuid=<uuid> | returns credentials for specified vCenter/ESX uuid | GET /api/credentials/vmware/$uuid=00000000-0000-0000-0000-002590943c84

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
address | vCenter/ESC address | string | always
username | credential username | string | always
password | credential password encoded in base64 | string | always


## Examples

### Sample Request

```
GET api/credentials/vmware/?uuid=00000000-0000-0000-0000-002590943c84"
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```
{
    "data": {
        "address": "10.101.2.266",
        "password": "dW5pdHJlbmRzMQ==",
        "username": "root"
    },
    "timestamp": 1455744854
}



```
