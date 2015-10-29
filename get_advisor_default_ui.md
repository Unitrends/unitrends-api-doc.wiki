# (GET)/advisor/default-ui

## Description

Get the default UI for the appliance, either "rrc" or "satori".

## Request

### Syntax

```
GET /api/advisor/default-ui
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

## Response

200 success

### Parameters

Returns a string for the default UI.

## Examples

### Sample Request

```
GET /api/advisor/default-ui
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

```

{
    "default": "satori",
    "timestamp": 1445283982

}


```
