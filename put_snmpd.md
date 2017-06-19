# (PUT)/snmpd

## Description

Modifies the SNMP daemon configuration.  If no sid is specified, the configuration information is modified on the local appliance.

## Request

### Syntax

```
PUT /api/snmpd/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The body of the request contains the snmpd configuration information.

Name | Description | Type | Required
--- | --- | --- | ---
community | SNMP v1/v2c community string, defaults to public | string | required
enabled | flag to indicate if traps will be sent to this location or not | int | required
 | 0 = no, 1 = yes | 

## Response

### Parameters

## Examples

### Sample Request

```
PUT /api/snmpd/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324


        {
            "community": "notpublic",
            "enabled": 0
        }


```

### Sample Response

```
HTTP 200 (OK) on success

```

Failure to update the SNMP daemon configuration will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
