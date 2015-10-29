# (DELETE)/mail-config/{parameter}?sid={sid}

## Description

Deletes all email recipients by emptying the recipient string for the specified parameter.

## Request

### Syntax

```
DELETE /api/mail-config/{parameter}?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Valid parameters that may be deleted are as follows:

Parameter | Description
--- | ---
bp | BP (system) reports email recipients
failure | failure report email recipient
schedule | schedule summary email recipients
replication | replication report email recipients


## Response

### Parameters

## Examples

### Sample Request

```
DELETE /api/mail-config/failure/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324


```

### Sample Response

HTTP Status: 200 (OK)

Failed mail recipient deletion will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format).
