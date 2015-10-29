# (DELETE)/credentials/{id}

## Description

Delete the credential with the specified id.  If the credential is associated with any client, application, or instance, the deletion will fail.

## Request

### Syntax

```
DELETE /api/credentials/{id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Required
--- | --- | ---
ClientId | The client ID we want to delete | Yes

### Response

Status code, Status string

#### Parameters


### Examples

#### Sample Request

```
DELETE /api/credentials/12
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

```
200 Success
```
