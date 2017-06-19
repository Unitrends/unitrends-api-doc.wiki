# (POST)/joborders/copy/{id}

## Description

Creates a copy of the joborder and prepends the name of the new one with "Copy of ".  This is used most-often when users want to share certain joborder/schedule options but then the items that are backed up.

## Request

### Syntax

```
POST /api/joborders/copy/{id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

One and only one joborder ID may be specified.

### Response

200 success

#### Parameters

[Provide description of all return values here]

### Examples

#### Sample Request

```
PUT /api/joborders/copy/14/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

Successful creation of a new joborder, and its id is 15

HTTP Status: 201 (Created)

Result Object:
```
{
   "result": [
       {
           "id": 15
       }
   ]
}

```


Failed creation of a joborder will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
