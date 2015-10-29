# (PUT)/storage/online/{id}
# (PUT)/storage/offline/{id}

## Description

Connect the specified storage and make it available for use, i.e., "online" or take "offline" so as not available for use.

## Request

### Syntax

```
PUT api/storage/online/{id}
PUT api/storage/offline/{id}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
/{id}| take offline or online the storage specified by id | PUT/api/storage/offline/1
/{sid} | take offline or put online the storage on system specified by sid | PUT /api/storage/online/2?sid=3

### Response

200 success

#### Parameters

[Provide description of all return values here]

### Example 1

#### Sample Request

```
PUT api/storage/online/2?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response
```
{
    "result": [
        {
            "code": "0"
        }
    ]
}
```

### Example 2

#### Sample Request

```
PUT api/storage/offline/4/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response
```
{
    "result": [
        {
            "code": "0"
        }
    ]
}
```


