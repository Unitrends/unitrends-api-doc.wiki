# (DELETE)/credentials/bind/client

## Description

Delete the association of credentials to the specified client's application.  Note that this does not delete the credentials or the client's application, only the binding between the two.

## Request

### Syntax

```
DELETE /api/credentials/bind/client/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

None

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
    "clientID": 3,
    "appID": 50,
}

```

#### Sample Response

```
200 Success
```
