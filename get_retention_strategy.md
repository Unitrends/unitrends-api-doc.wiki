# (GET)/retention/strategy

## Description

Gets the retention strategy of the specified system or the local system

## Request

### Syntax

```
GET /api/retention/strategy/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Optional Parameters

Name | Description | Example
---- | ---- | ----
sid | return the retention strategy of the specified system, if not mentioned gets the local system's retention strategy | GET /api/retention/strategy/?sid={sid}

### Response

200 success

#### Parameters

Name | Description | Type
--- | --- | ---
strategy | 'MinMax' or 'GFS' | string

### Example

#### Sample Request

```
GET /api/retention/strategy
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

```
{
    "data":
        {
            "strategy": "GFS"
        }
}



```