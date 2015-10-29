# (PUT)/advisor/default-ui/{ui}
## Description

Updates the default user interface on the local appliance to the parameter passed in, either 'satori', or 'rrc'.

## Request

### Syntax

```
PUT /api/advisor/default-ui/satori
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

## Response

### Parameters

## Examples

### Sample Request

```
PUT /api/advisor/default-ui/rrc
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

HTTP Status: 200 (OK)

Failed UI update will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
