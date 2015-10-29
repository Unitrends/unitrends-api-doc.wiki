# /users {#Users}

Manage users in the environment

## Resource URL

https://{applianceaddress}/api/users

## Related Resources

[/users/{id}](users_id)

## Methods

The following methods are supported for the /users resource:

[(GET)/users](get_users)

[(POST)/users](users_post)

## Response

For list APIs the response type is:

```
[
    "data": [
         {
            "id": 1,
            "name": "root",
            "superuser": true,
            "vault_user": false,
            "customers": [],
            "locations": [],
            "systems": []
        },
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
