# (PUT)/storage/vc

## Description

Modifies vc storage allocation for the specified system.  If no system id is specified, the vc storage on the local system will be modified.

## Request

### Syntax

```
PUT /api/storage/vc/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Index | Value | Type | Required
--- | --- | --- | ---
allowed| allowed amount of vc space in GB | float | always


### Response

200 success

### Examples

#### Sample Request

```
PUT /api/storage/vc/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

        {
            "allowed": 2              
        }

#### Sample Response

Successful modification of vc storage allocation, showing new value.

HTTP Status: 200 (OK)

#### Sample Response
```
{
    "allowed": 2,
    "timestamp": 1420386857
}
```
