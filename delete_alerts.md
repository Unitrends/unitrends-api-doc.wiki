# (DELETE)/alerts/{id}

## Description

Closes the alert with the specified id for the specified appliance, marking it as resolved.  The user must specify the system ID on which the alert is to be closed.  Users are allowed to close any alert, so the API depends on the caller to ensure that any warning messages are displayed prior to the alert being dismissed.  The API puts an entry in the audit log when the alert is dismissed.

## Request

### Syntax

```
DELETE /api/alerts/{id}/sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description |  Type | Required
--- | --- | --- | --
sid | on the URL, the id of the system on which the alert exists | long | required
id| The alert ID we want to dismiss | long | required

### Response

Status code, Status string

#### Parameters


### Examples

#### Sample Request

```
DELETE /api/alerts/75/?sid=3
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

```
HTTP 200 (OK) on success

```

Failure to resolve the alert will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format).
