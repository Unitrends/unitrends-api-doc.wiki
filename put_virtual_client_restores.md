# (PUT)/virtual_client/restores/{action}/{id}

## Description

Performs the specified action for "virtual restores" to the WIR failover client, which are used to keep it up to date with the real client.  Valid actions are _start_ and _stop_ to start and stop virtual restores.

## Request

### Syntax

```
PUT /api/virtual_clients/restores/{action}/{id}
PUT /api/virtual_clients/restores/start/{id}
PUT /api/virtual_clients/restores/stop/{id}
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
PUT /api/virtual_clients/restores/start/12/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


HTTP Status: 200 (OK)


Failure to start or stop virtual restores to the virtual client will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)

