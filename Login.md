# (POST)/login

## Description

Authenticates the user to the appliance, returning the authentication token that is passed as part of  the HTTP header with all other REST API requests.

## Related Resources

[/logout](Logout)

## Request

### Syntax

```
POST /api/login
Host: <server host name>
Accept: application/json
```

### Parameters

The parameters are a JSON object with the following properties and values:

Name | Description | Type | Required
--- | --- | --- | ---
username | The name of the system user| string| yes
password | The user's password | string | yes


## Response

Index | Value | Type | Returned
--- | --- | --- | ---
id | user id | string | always
auth_token| authentication token | string | always
ad_user | user is logged in using Active Directory| boolean | always
superuser| user is a superuser| boolean | always
administrator | user is administrator | boolean | always
target | a replication target user | boolean | always
timeout | number of seconds the auth token is valid | int | always

## Examples

### Sample Request

```
POST api/login
Host: <server host name>
Accept: application/json

```
With the following POST data

```

{
   "username": "root",
   "password": "root's-password"
}

```

### Sample Response


```
{
  "id": 32,
  "superuser": true,
  "administrator": false,
  "ad_user": false,
  "target": false,
  "auth_token": "8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324"
}

```

If an invalid username/password combination is entered, the return looks like:

```

{
    "result": [
        {
            "code": "0",
            "message": "Invalid username or password.",
            "link": "http://kb.unitrends.com"
        }
    ]
}
```

