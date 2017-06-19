# (GET)/ports

## Description

Get ports information (currently only security level supported).  The API runs on the local system only.
** Please take care in setting security levels.  A Security of "High" will block http/https so that the REST APIs and UI cannot lower the security; it will need to be re-set by logging directly onto the machine and running a low-level script. **

## Request

### Syntax

```
GET /api/ports/?sid={local sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The user may optionally specify the local sid, or no sid.  This API does not work for managed systems.

### Response

200 success

#### Parameters

Name | Description | Type | Returned
--- | --- | --- | ---
security | security level | string | always
 - | One of "None", "Low", "Med", "High" |
dataport_count | Number of data ports open for the appliance when security level > "None" | int | always
- | default = 5 |

### Examples

#### Sample Request

```
GET /api/ports
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response
```
{
    "dataport_count": 5,
    "security": "None",
    "timestamp": 1457069287
}



```