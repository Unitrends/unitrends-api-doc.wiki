# (POST)/users

## Description

Creates a new user.

## Request

### Syntax

```
POST /api/users/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Index | Value | Type | Required
--- | --- | --- | ---
name | user name | string | required
superuser | is this a superuser? | boolean | required
password | the user's password | string | optional
self_service | special type of target user defined to allow the source to perform self-service operations. The source's name using name index is required. All other values are defined by the system. | boolean | optional
customers | customer privilege map | array | optional, if not superuser (1)
locations | location privilege map | array | optional, if not superuser (1)
systems | system privilege map | array | optional, if not superuser (1)
assets | protected assets privilege map | array | optional, if not superuser (1)
user_role | user role map | array | only if role-based user 
- | name | backup_operator, restore_operator, operator
- | level | 2, 3, 4

(1) not supported in Release 1.

### Response

### Parameters

HTTP code 201 (HTTP OK) on success.

### Examples

#### Sample Request

```
POST /api/users
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
        "password":"1",
        "name":"maria",
        "superuser":false,
        "customers":{"0":{"id":1,"privilege_level":2}},
        "locations":{"0":{"id":1,"privilege_level":2}},
        "systems":{"0":{"id":1,"privilege_level":2}},
        "user_role":{"level":1},
        "ADuser":false
}


```

### Sample Response


Successful creation of a new user, id is 15

HTTP Status: 201 (Created)

Result Object:
```
{
   "result": [
       {
           "id": 15
       }
   ]
}

```

Failed user creation will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)