# (GET)/credentials/full/{id}

## Description

Get specified credentials for the local system.

## Request

### Syntax

```
GET /api/credentials/full/{id}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters


Filter | Description | Example
---- | ---- | ----
/{id}| return only the credential specified by id | GET /api/credentials/full/60

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
credential_id | credential ID | int | always
username | credential username | string | always
is_default | the default credential or not | boolean | always
passwrd | credential password encoded in base64 | string | always

## Examples

### Sample Request

```
GET /api/credentials/full/4
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```

{
    "data": {
        "credential_id": 4,
        "is_default": false,
        "password": "dW5pdHJlbmRzMQ==",
        "username": "root"
    },
    "timestamp": 1460587161
}


```
