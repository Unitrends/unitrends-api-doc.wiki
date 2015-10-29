# (DELETE)/traps/destinations/{destination id}

## Description

Removes the trap destination with the specified ID.  The user must specify the system ID on which the trap destination is to be removed.

## Request

### Syntax

```
DELETE /api/traps/destinations/{destination id}/sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description |  Type | Required
--- | --- | --- | --
sid | on the URL, the id of the system on which the trap destination exists | long | required
id| The destination id we want to remove | long | required

### Response

Status code, Status string

#### Parameters


### Examples

#### Sample Request

```
DELETE /api/traps/destinations/3/?sid=3
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

```
HTTP 200 (OK) on success

```

Failure to delete a trap destination will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format).
