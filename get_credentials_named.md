# (GET)/credentials

## Description

Get list of named credentials defined on the specified system.  If no system is specified, credentials for the local system are retrieved.  Note that due to security reasons, the passwords are never returned to the caller.

## Request

### Syntax

```
GET /api/credentials/named/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
&sid=<sid> | return named credentials for specified system id only | GET /api/credentials/named/?sid=1

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
credential_id | credential ID | int | always
username | credential username | string | always
domain | domain for this credential | string | if defined
display_name | display name associated with credential | string | if defined
is_default | the default credential or not | boolean | always


## Examples

### Sample Request

```
GET /api/credentials/named/?sid=1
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
    "timestamp": 1420030323
}


```
