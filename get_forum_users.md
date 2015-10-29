# (GET)/forum/users

#(GET)/forum/users/{user_id}

## Description

Get forum user information for one or more users.

## Request

### Syntax

```
GET /api/forum/users/{id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>}
```

### Parameters

The following parameters may be specified on the URL to filter the user information returned.


Name | Description | Required
--- | --- | 
?sid={sid} | The system ID for the system for which we want to get forum user info | No
{user_id} | the ID of the user for which we want to get forum user credentials | No


### Response


#### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
id | user ID | string | always
username | user name | string | always
credentials | array of forum credentials for this user | array | always, may be empty

The credentials array is the same as the one used by the [Credentials](Credentials) resource:

Index | Value | Type | Returned
--- | --- | --- | ---
credential_id | credential ID | int | always
username | credential username | string | always
domain | domain for this credential | string | if defined
display_name | display name associated with credential | string | if defined
is_default | the default credential or not | boolean | always


### Examples

#### Sample Request

```
GET /api/forum/users/4/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```
[
    "data": [
        {
            "id": 4,
            "username": "joe",
            "credentials": {
                    "credential_id": 3,
                    "username": "joe@acme.com",
                    "display_name": "Joe's forum account",
                    "is_default": false
            }
        },
```
