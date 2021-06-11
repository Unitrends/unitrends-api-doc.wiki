# (PUT)/users/{id}

## Description

Updates the user with the specified id on the specified system.  Updating AD user role uses id 0.

## Request

### Syntax

```
PUT /api/users/{id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Index | Value | Type | Required
--- | --- | --- | ---
name | user name | string | optional
superuser | _true_ or _false_ | boolean | optional
password | the user's password | string | optional
current_password | the user's current password | string | only if _password_ is present and _override_ is false
customers | customer privilege map | array | optional, if not superuser (1)
locations | location privilege map | array | optional, if not superuser (1)
systems | system privilege map | array | optional, if not superuser (1)
assets | protected assets privilege map | array | optional, if not superuser (1)
user_role | user role map | array | only if role-based user

|Map|Index|Value(s)|
|-|-|-|
User Role | name | backup_operator, restore_operator, operator|
User Role | level | 2, 3, 4


(1) not supported in Release 1.

### Response

### Parameters

200 (HTTP OK) on success.

### Examples

#### Sample Request

```
PUT /api/users/34/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
        "password":  "new_password",
        "current_password": "original_pwd"
}

```

### Sample Response

HTTP Status: 200 (OK)

Failed user changes will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)