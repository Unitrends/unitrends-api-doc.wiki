# (PUT)/credentials/bind/client/{credential_id}

## Description

Binds the specified credential to the specified client application on the selected system.

## Request

### Syntax

```
PUT /api/credentials/bind/client/{credential-id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The body of the request contains an array of clients objects.

Name | Description | Type | Required
--- | --- | --- | ---
clientID | id of the client being bound to this credential | long | true
credential_display | display name of the credential | string | optional
name | name of the cient | string | optional
appID | id of the client's application being bound to this credential | long | false

## Response

### Parameters

## Examples

### Sample Request
Binding the specified credential to the specified client application

```
PUT /api/credentials/bind/client/5/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
    "clients": [
        {
          "clientID": 3,
          "appID": 51,
          "credential_display": "Admin",
          "name": "UXSP2013"
        },
        {
          "clientID": 4,
          "appID": 51,
          "credential_display": "Admin",
          "name": "UXSP2013"
        }
      ]
}

```

Binding the specified credential to the specified client 

```
PUT /api/credentials/bind/client/5/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
      "clients": [
        {
          "clientID": 3,
          "credential_display": "Admin",
          "name": "SQLSVR2012"
        },
        {
          "clientID": 4,
          "credential_display": "Admin",
          "name": "UXSP2013"
        }
      ]
}

```

### Sample Response

```
HTTP 200 (OK) on success

```

Failure to bind the credentials will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)