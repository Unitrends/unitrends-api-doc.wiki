# (DELETE)/joborders/{id}

## Description

Delete the joborder with the specified id.

## Request

### Syntax

```
DELETE /api/joborders/{id}/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Required
--- | --- | ---
id| The id of the joborder we want to delete | Yes

### Response

Status code, Status string

#### Parameters


### Examples

#### Sample Request

```
DELETE /api/joborders/12/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

```
200 Success
```
