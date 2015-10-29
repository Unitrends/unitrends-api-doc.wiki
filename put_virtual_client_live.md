# (PUT)/virtual_client/live/{action}/{id}

## Description

Performs the specified "going live" action on the virtual client by id.  Valid actions are _start_ and _stop_ to start and stop the client in live mode.

## Request

### Syntax

```
PUT /api/virtual_clients/live/{action}/{id}
PUT /api/virtual_clients/live/start/{id}
PUT /api/virtual_clients/live/stop/{id}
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
PUT /api/virtual_clients/live/start/12/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


HTTP Status: 200 (OK)


Failure to start or stop live mode for the virtual client will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)


