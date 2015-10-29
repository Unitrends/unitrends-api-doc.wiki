# (PUT)/restore/shares/credentials

## Description

Updates the username and password is for the CIFS shares associated with FLR restores.

## Request

### Syntax

```
PUT /api/restore/shares/credentials/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Index | Value | Type | Required
--- | --- | --- | ---
name | user name | string | optional
password | the user's password | string | optional, to clear a password use ""

(1) not supported in Release 1.

## Response

### Parameters

200 (HTTP OK) on success.

## Examples

### Sample Request

```
PUT /api/restores/shares/credentials
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
        "password":  "new_password"
}

```

## Sample Response

HTTP Status: 200 (OK)

Failed credentials updates will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format).
