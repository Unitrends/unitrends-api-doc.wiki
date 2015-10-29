# (GET)/storage/wwn

## Description

Returns the system World Wide Name (WWN) if specified. This is a unique identifier in storage technologies, including FibreChannel.

## Request

### Syntax

```
GET /api/storage/wwn/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
?sid={id} | return the wwn for the specified system | GET /api/storage/wwn/?sid=1

### Response

200 success with WWN string if defined, or empty string if not defined.

#### Parameters

### Examples

#### Sample Request

```
GET /api/storage/wwn/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

```

{
    "wwn": "iqn.1995-11.com.unitrends:92976a6e3c2f<"
}

```
