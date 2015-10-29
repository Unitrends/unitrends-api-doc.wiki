# (GET)/license/summary

## Description

Get the license summary information for the specified system.

## Request

### Syntax

```
GET /api/license/summary/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
title | license short information | string | always
- | if PHYS class, return Appliance type, e.g., License: Recovery-823 |
- | else, return class, e.g., ENTRB |

## Examples

### Sample Request

```
GET /api/license/summary/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

```
{
    "title": "License: ENTRR"
}

```
