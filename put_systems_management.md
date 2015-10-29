# (PUT)/systems/add-management

## Description

Promotes a system with the role of a "Non-Managed Replication Source" to a managed system, with a role of "Managed Replication Source".  The user must specify the id of the system and administrative credentials when adding it.


## Request

### Syntax

```
PUT /api/systems/add-management
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
id | system id | long | always
credentials | use this credential entry to manage the source | array | required
 | username | string | system username
 | password | string | system password


## Response

The API returns either success (HTTP: OK) or fails with status 500 and an error code and message.

### Parameters

## Examples

### Sample Request

```
PUT api/systems/add-management
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

data passed in:

```
{
   "id" : 1,
   "credentials": {
        "username": "my-admin",
        "password": "my-password"
   }
}
```

### Sample Response

HTTP Status: 200 (OK)



Failed system modification will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)