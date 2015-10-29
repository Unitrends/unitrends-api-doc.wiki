# (POST)/logout

## Description

Logs off the user, destroying the authentication cookie used for authentication.

## Related Resources

[/login](Login)

## Request

### Syntax

```
POST /api/logout
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The parameters are a JSON object with the following properties and values:

Name | Description | Type | Required
--- | --- | --- | ---
cookie | The authentication cookie to be destroyed | string | yes


## Response

HTML 200 (OK)

## Examples

### Sample Request

```
POST /api/logout
Host: <server host name>
Accept: application/json
```

```
{
  "cookie": "8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324"
}

```

