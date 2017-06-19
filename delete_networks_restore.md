# (DELETE)/networks/restore

## Description

Stops a network auto-restore to prior settings.  This is applicable if a prior call to [PUT /api/networks](put_networks) included *auto_restore* as true.

## Request

### Syntax

```
DELETE /api/networks/restore/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

&sid={sid} - system id of the system on which we want to stop the restore.


## Response

200 (OK)

### Parameters

## Examples

### Sample Request

```
DELETE /api/networks/restore/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324


```

### Sample Response

HTTP Status: 200 (OK)

Failure to stop a network auto-restore will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
