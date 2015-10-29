# (GET)/restore/shares/credentials

## Description

Get the username and indicates if the password is set or not for CIFS shares associated with FLR restores.

## Request

### Syntax

```
GET /api/restore/shares/credentials/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Required
--- | --- | ---
sid | The system ID for the system for which we want to get credentials| No

## Response


### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
username | name of user for the FLR shares | string | always
password_set | true if the password is set, false if not | boolean | always

## Examples

### Sample Request

```
GET /api/restore/shares/credentials/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```
[
   "credentials": {
          "username": "Administrator",
          "password_set": true
   }
]
```
