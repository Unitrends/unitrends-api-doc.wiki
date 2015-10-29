# (GET)/credentials/application

## Description

Get list of credentials for the specified client and application.

## Request

### Syntax

```
GET /api/credentials//application?sid={sid}&cid={cid}&aid={aid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Filters include:

Filter | Description | Required? | Example
---- | ---- | ----
&cid={cid} | return information for client ID | Required | GET /api/credentials/application/?sid=1&cid=2
&sid={sid} | return credentials for specified system id  | Required  | GET /api/credentials/application/?sid=1&cid=2
&aid={aid} | return credentials for the specified app ID only | Required | GET /api/credentials/application/?sid=1&cid=2&aid=40 |


## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
credential_id | credential ID | int | always
display_name | display name associated with credential | string | always
username | credential username | string | always
is_default | the default credential or not | boolean | always


## Examples

### Sample Request

```
GET /api/credentials/application/?sid=1&cid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```

{
    "data": [
        {
            "credential_id": 1,
            "display_name": "Admin",
            "is_default": false,
            "username": "Administrator"
        },
        {
            "credential_id": 2,
            "display_name": "vmware-regular",
            "is_default": false,
            "username": "root"
        }
    ],
    "timestamp": 1419953237
}


```
