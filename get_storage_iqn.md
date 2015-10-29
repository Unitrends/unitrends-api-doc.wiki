# (GET)/storage/iqn

## Description

Returns the iSCSI qualified name (iqn) for the specified system.

## Request

### Syntax

```
GET /api/storage/iqn/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
?sid={id} | return the iqn for the specified system | GET /api/storage/iqn/?sid=1

### Response

200 success with string name of SCSI iqn for the system.

#### Parameters

### Examples

#### Sample Request

```
GET /api/storage/iqn/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

```

{
    "iqn": "iqn.1995-11.com.unitrends:92976a6e3c2f<"
}

```
