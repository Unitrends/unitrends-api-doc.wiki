# (PUT)/virtual_client/audit/{action}/{id}

## Description

Performs the specified audit action on the virtual client by id.  Valid actions are _start_ and _stop_ to start and stop audit.

## Request

### Syntax

```
PUT /api/virtual_clients/audit/{action}/{id}
PUT /api/virtual_clients/audit/start/{id}
PUT /api/virtual_clients/audit/stop/{id}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

One virtual client ID must be specified

## Response

200 success

### Parameters

None.

## Examples

### Sample Request

```
PUT /api/virtual_clients/audit/start/12/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


HTTP Status: 200 (OK)


Failure to start or stop audit mode for the virtual client will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)



