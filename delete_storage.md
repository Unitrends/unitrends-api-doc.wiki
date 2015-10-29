# (DELETE)/storage/{id}

## Description

Delete the storage on the specified system with the specified id.

## Request

### Syntax

```
DELETE /api/storage/{id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Required
--- | --- | ---
id| The ID of the storage we want to delete | Yes
sid | The system ID on which the storage is located | Yes

## Response

Status code, Status string

### Parameters


## Examples

### Sample Request

```
DELETE /api/storage/12/?sid=3
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

```
200 Success
```
