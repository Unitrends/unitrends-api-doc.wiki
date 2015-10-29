# (PUT) /traps/test

## Description

Sends a test trap to all configured and enabled trap destinations.  If a system ID is not specified, the local system is assumed.

## Request

### Syntax

```
PUT /api/traps/test/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters


## Response

200 OK

### Parameters


## Examples

### Sample Request

```
PUT /api/traps/test
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```


```