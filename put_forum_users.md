# (PUT)/forum/users/{user_id}

## Description

Updates the forum credentials for the specified user.

## Request

### Syntax

```
PUT /api/forum/users/{user_id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The ID of the user for which we are saving forum information must be provided on the URL, and the body of the request contains the forum ID.  If an existing forum id is provided, these credentials are bound as the forum credentials for the specified user else, an error is returned.

Name | Description | Type | Required
--- | --- | --- | ---
forum_id | forum id | long | true

## Response

### Parameters

## Examples

### Sample Request

```
PUT /api/forum/users/1/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
      "forum_id": 3
}

```

### Sample Response

```
HTTP 200 (OK) on success

```

Failure to update  the forum credentials and/or association with a user will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)