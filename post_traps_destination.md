# (POST)/traps/destinations

## Description

Creates a new destination for SNMP traps.

## Request

### Syntax

```
POST /api/traps/destinations/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The body of the request contains the trap destination configuration info:

Name | Description | Type | Required
--- | --- | --- | ---
community | SNMP v1/v2c community string, defaults to public | string | always
destination | hostname or IP address to which traps will be sent | string | always
enabled | flag to indicate if traps will be sent to this location or not | int | always
 | 0 = no, 1 = yes | 

## Response

### Parameters

## Examples

### Sample Request

```
POST /api/traps/destinations/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324


        {
            "community": "public",
            "destination": "my-trap-location.com",
            "enabled": 1
        }


```

### Sample Response

```
HTTP 201 (Created) on success

```

Failure to create a trap destination will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
