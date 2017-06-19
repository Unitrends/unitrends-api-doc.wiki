# (PUT)/optimize/?sid={sid}

## Description

Modify optimation settings.  

## Request

### Syntax

```
PUT/api/optimize/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

#### Parameters


Parameter | Description | Type | Required
--- | --- | --- | ---
mux | new mux value | int | optional, only if changing
deduplevel | new dedup level | int | optional, only if changing

        
### Examples

#### Sample Request

```
PUT/api/optimize/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
    "mux": 8,
    "deduplevel": 2
}

```

### Sample Response

HTTP Status: 200 (OK)
