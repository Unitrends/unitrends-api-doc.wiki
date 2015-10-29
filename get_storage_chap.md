# (GET)/storage/chap

## Description

Returns the CHAP username, if defined.

## Request

### Syntax

```
GET /api/storage/chap/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
?sid={id} | return the CHAP username for the specified system | GET /api/storage/chap/?sid=1

### Response

200 success with string name of the CHAP username if defined.

#### Parameters

### Examples

#### Sample Request

```
GET /api/storage/chap/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

```

{
    "username": "chap_admin"
}

```
