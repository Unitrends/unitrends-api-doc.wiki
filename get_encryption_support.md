# (GET)/encryption/support

## Description

Returns the encryption support status.

## Request

### Syntax

```
GET /api/encryption/support/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
EncryptionSupported | encryption supported or not | string | always
- | "1" - is supported |
- | "0" - is not supported |
system_id | system id | long | always
system_name | system name | string | always


## Examples

### Sample Request

```
GET /api/encryption/support
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```

{
    "data": [
        {
            "EncryptionSupported": "1",
            "system_id": 5,
            "system_name": "UEB-2"
        },
        {
            "EncryptionSupported": "1",
            "system_id": 1,
            "system_name": "UEB-CentOS6-lmc"
        }
    ],
    "timestamp": 1416919519
}



```
