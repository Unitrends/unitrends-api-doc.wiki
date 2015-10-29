# (GET)/advisor/switch

## Description

**For Advanced Users or Support Personnel Only**

This API is used to help determine if a switch to Satori is feasible given the appliance configuration.

## Request

### Syntax

```
GET /api/advisor/switch
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

## Response

200 success

### Parameters

The response is a _switch_ parameter of true or false, which indicates if the user can switch, and a _messages_ array of things that were checked by the advisor.

## Examples

### Sample Request

```
GET /api/advisor/switch
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

```
{
     "switch": true,
     "messages": [
           "messages about what was checked on the system."
     ]
}

```
