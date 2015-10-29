# (PUT)/storage/d2d

## Description

Modifies d2d storage allocation for the specified system.  If no system id is specified, the instant recovery storage on the local system will be modified.

## Request

### Syntax

```
PUT /api/storage/d2d/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Index | Value | Type | Required
--- | --- | --- | ---
allowed| allowed amount of d2d space in GB | float | always


### Response

200 success

### Examples

#### Sample Request

```
PUT /api/storage/d2d/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

        {
            "allowed": 400              {
        }

#### Sample Response

Successful modification of d2d storage allocation, showing new value.

HTTP Status: 200 (OK)

#### Sample Response
```
{
    "allowed": 400,
    "timestamp": 1420386857
}
```
