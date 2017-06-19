# (DELETE)/credentials/bind/client

## Description

Delete the association of credentials to the specified client'(s) application(s).  Note that this does not delete the credentials or the client's application, only the binding between the two.

## Request

### Syntax

```
DELETE /api/credentials/bind/client/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

An array of array of client information, with each item containing both an application id and a client id.

### Response

Status code, Status string

#### Parameters


### Examples

#### Sample Request

```
DELETE /api/credentials/bind/client
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
{
    "clients": [
        {
            "clientID": 3,
            "appID": 50
        },
        {
            "clientID": 5,
            "appID": 40
        }
    ]
}

```

#### Sample Response

```
200 Success
```
