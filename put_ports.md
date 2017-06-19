# (PUT)/ports

## Description

Modifies the port security level on the local appliance.  Valid security levels are "None", "Low", "Med", or "High".
** Please take care in setting security levels.  A Security of "High" will block http/https so that the REST APIs and UI cannot lower the security; it will need to be re-set by logging directly onto the machine and running a low-level script. **

## Request

### Syntax

```
PUT /api/ports
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
security | New security level | string | required
 - | One of "None", "Low", "Med", "High" |
password | OS root password | string | required

## Response

200 OK

## Examples

### Sample Request

```
PUT /api/ports/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```
```

{
        "security": "Low",
        "password": "myospass"
}


```

### Sample Response

HTTP Status: 200 (OK)

Failed port security entry changes will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format).
