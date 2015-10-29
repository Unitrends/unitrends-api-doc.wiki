# (DELETE)/forum/users/{user_id}

## Description

Deletes the forum credentials for the specified user.

## Request

### Syntax

```
DELETE /api/forum/users/{user_id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The ID of the user for which we are deleting forum information must be provided on the URL, and the body of the request contains 'delete_credential' which when set, the credential is deleted if it isn't associated with another user. The association for the root user cannot be deleted.

Name | Description | Type | Required
--- | --- | --- | ---
delete_credential | deletes the credentials when true | boolean | true

## Response

### Parameters

## Examples

### Sample Request

```
DELETE /api/forum/users/2/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
      "delete_credential":true
}

```

### Sample Response

```
HTTP 200 (OK) on success

```

Failure to delete the forum credentials and/or association with a user will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)