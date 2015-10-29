# (DELETE)/credentials/bind/psa/{psa-id}

## Description

Delete the association of credentials to the specified psa tool.  Note that this does not delete the credentials nor the psa tool, only the binding between the two.

## Request

### Syntax

```
DELETE /api/credentials/bind/psa/{psa-id}/?sid={sid}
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
DELETE /api/credentials/bind/psa/3/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

```

#### Sample Response

```
200 Success
```
