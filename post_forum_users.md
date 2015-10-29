# (POST)/forum/users

## Description

Creates a new forum user credential and binds it to the specified user id.

## Request

### Syntax

```
POST /api/forum/users/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
user_id | the id of the user to which we want to associate this forum credential | long | true
forum_username | forum username | string | true
forum_password | forum password| string | true
display_name | the display name for this credential | string | false
domain | domain name for this credential | string | false

### Response

### Parameters

HTTP code 201 (HTTP OK) on success.

### Examples

#### Sample Request

```
PUT /api/forum/users
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
        "user_id": 1,
        "forum_username": "chico_dog@grok.com"
        "forum_password": "i_like_food",
        "display_name": "main_forum",
        "domain":"forum"
}

```

### Sample Response


Successful creation of a new forum user, id is 14, associated with user id 1.

HTTP Status: 201 (Created)

Result Object:
```
{
   "result": [
       {
           "forum_id": 14
       }
   ]
}

```

Failed forum user creation will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
