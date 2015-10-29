# (DELETE)/date-time/ntpservers/?sid={sid}

## Description

Deletes the date-time configuration for the ntp servers parameter, in a case where the user wishes to delete them all.

## Request

### Syntax

```
DELETE /api/date-time/ntpservers/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

/?sid={sid} - system id on which the ntp servers are to be deleted

## Response

HTTP Status: 200 (OK)

### Parameters

## Examples

### Sample Request

```
DELETE /api/date-time/ntpservers/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324


```

### Sample Response

HTTP Status: 200 (OK)

Failed deletion of the ntp-servers will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
