# (GET)/users/{id}

## Description

Get the user with the specified id.

## Request

### Syntax

```
GET api/users/{id}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Required
--- | --- | ---
systemId | The system ID for the system for which we want to get users | No

### Response


#### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
id | user ID (-1 if Active Directory user) | long | always
system_id | system ID of the system on which the user is defined | long | always
superuser | is this a superuser? | Boolean | always
customers | customer privilege map | array | if not superuser
locations | location privilege map | array | if not superuser
systems | system privilege map | array | if not superuser

### Examples

#### Sample Request

```
GET api/users/34
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```
[
    "data": [
        {
            "id": 34,
            "name": "grok-manage",
            "superuser": false,
            "vault_user": false,
            "customers": [
                {
                    "id": 1,
                    "privilege_level": 2
                }
            ],
            "locations": [],
            "systems": [],
            "administrator": false
        },
```
