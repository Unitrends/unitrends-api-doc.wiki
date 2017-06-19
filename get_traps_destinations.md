# (GET)/traps/destinations

## Description

Returns the configured SNMP trap destinations.

## Request

### Syntax

```
GET /api/traps/destinations/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include: _sid_, to return the trap destinations from the specified system only.

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
id | trap destination id | int | always
community | SNMP v1/v2c community string, defaults to public | string | always
destination | hostname or IP address to which traps will be sent | string | always
enabled | flag to indicate if traps will be sent to this location or not | int | always
 | 0 = no, 1 = yes | 


## Examples

### Sample Request

```
GET /api/traps/destinations/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```


{
    "data": [
        {
            "community": "public",
            "destination": "notifications.unitrends.com",
            "enabled": 1,
            "id": 1
        },
        {
            "community": "public",
            "destination": "mdc-ueb",
            "enabled": 0,
            "id": 3
        }
    ],
    "timestamp": 1441157729
}



```
