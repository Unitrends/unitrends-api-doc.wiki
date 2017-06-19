# (PUT)/replicas/restores/{action}/{id}

## Description

Performs the specified action for "virtual restores" to the replica VM, which are used to keep it up to date with the original VM.  Valid actions are _start_ and _stop_ to start and stop virtual restores.

## Request

### Syntax

```
PUT /api/replicas/restores/{action}/{id}
PUT /api/replicas/restores/start/{id}
PUT /api/replicas/restores/stop/{id}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

One replica ID must be specified

## Response

200 success

### Parameters

None.

## Examples

### Sample Request

```
PUT /api/replicas/restores/start/12/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


HTTP Status: 200 (OK)


Failure to start or stop virtual restores to the replica will return HTTP Status 500 with a result object with an error message