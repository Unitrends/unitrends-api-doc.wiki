# (GET)/drtest/?sid={sid}

## Description

Returns 'true' if backup-copy(hot) target is the Unitrends Cloud, false if not.

## Request

### Syntax

```
GET /api/drtest/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

#### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
sid | on URL, get backup-copy(hot) target type for given system | GET /api/drtest/?sid=1


#### Response

### Examples

#### Sample Request

```
GET /api/drtest
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

```

### Sample Response


```

{
    "data": true,
    "timestamp": 1465915266
}

```