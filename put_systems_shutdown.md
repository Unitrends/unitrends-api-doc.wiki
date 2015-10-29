# (PUT)/systems

## Description

Shuts down the system to which the user is connected, and optionally reboots it.

## Request

### Syntax

```
PUT /api/systems/shutdown
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
password | system password | string | always
restart | restart system after shutdown | boolean | optional (default false)


## Response

### Parameters

## Examples

### Sample Request

```
PUT api/systems/shutdown
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

data passed in:

```
{
   "password" : "my_os_password",
   "restart": true
}
```

### Sample Response

HTTP Status: 200 (OK)



Fail to initiate shutdown/restart will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
