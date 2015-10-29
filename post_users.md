# (POST)/users

## Description

Creates a new user.  _Not Supported in Release 1._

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
customers | customer privilege map | array | optional, if not superuser (1)
locations | location privilege map | array | optional, if not superuser (1)
systems | system privilege map | array | optional, if not superuser (1)
assets | protected assets privilege map | array | optional, if not superuser (1)

(1) not supported in Release 1.

### Response

### Parameters

HTTP code 201 (HTTP OK) on success.

### Examples

#### Sample Request

```
PUT /api/users
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
        "name":  "maria",
        "superuser": false,
        "customers" [
              {
                 "id": 1,
                 "privilege_level" 2
             }
        ]
        "password":  "new_password"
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
