# (POST)/retention/strategy

## Description

Sets the retention strategy of the system

## Request

### Syntax

```
POST /api/retention/strategy
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
strategy | retention strategy; 'GFS' or 'MinMax' | string | always
sid | system ID | int | optional

## Response

201 Created

## Examples

### Sample Request

```
POST /api/retention/strategy/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```
```
{
   "strategy": "GFS"
}

```

### Sample Response

HTTP Status: 201 (Created)

Failed retention strategy setting will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
