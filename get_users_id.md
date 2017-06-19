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
user_role | user role information | object | if a manage user with roles


Manage users can have their access levels further restricted by defining operator levels, with names, and potentially scope and options.  The user_roles can have the following values:

Index | Value | Type | Returned
--- | --- | --- | ---
level | numberic value of role access | long | if defined
      | 1 = manager with no restrictions |
      | 2 = backup_operator |
      | 3 = restore_operator |
      | 4 = operator (can do backup and restore) |
name | string representation of level | string | if defined
 | backup_operator |
 | restore_operator |
 | operator |
recover_options | a string of options that restrict recovery | string | if defined
 | format: "option1;option2;option3" |
 | where valid options are
 |    no_download, files_only,
 |    orig_only, no_in_place
 | or suffix, where suffix is "suffix:<suffix1>,<suffix2>, <suffix3>"
scope | a string of instances that restore recovery | string | if defined
 | format = "instance1, instance2, instance3"
 | instances are formatted as sysID_clientID_appID_instanceID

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
{
    "data": [
        {
            "administrator": false,
            "customers": [
                {
                    "id": 1,
                    "privilege_level": 2
                }
            ],
            "id": 51,
            "locations": [
                {
                    "id": 1,
                    "privilege_level": 2
                }
            ],
            "name": "New-Roles-Restore",
            "self_service": null,
            "source_id": null,
            "superuser": false,
            "systems": [
                {
                    "id": 1,
                    "privilege_level": 2
                }
            ],
            "user_role": {
                "level": 3,
                "name": "restore_operator",
                "recover_options": "files_only;orig_only",
                "scope": "1_121_1_331,1_121_5_332,1_121_5_333"
            },
            "vault_user": false
        }
    ],
    "supports_roles": true,
    "timestamp": 1485464114
}


```