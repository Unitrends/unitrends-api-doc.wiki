# (GET) /snmpd

## Description

Returns the SNMP daemon configuration.  If the system ID is not present, the daemon configuration is returned for the local system.

## Request

### Syntax

```
GET /api/snmpd/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include: _sid_, to return the daemon configuration from the specified system.

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
community | SNMP v1/v2c community string, defaults to notpublic | string | always
enabled | flag to indicate if the daemon is enabled or not | int | always
 | 0 = no, 1 = yes | 


## Examples

### Sample Request

```
GET /api/snmpd/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```


{
    "data": [
        {
            "community": "notpublic",
            "enabled": 1
        }
    ],
    "timestamp": 1457528613
}



```
