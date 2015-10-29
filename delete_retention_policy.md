# (DELETE)/retention/policy{id}

## Description

Deletes the retention policy specified by 'id'.

## Request

### Syntax

```
DELETE /api/retention/policy/{id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Required
--- | --- | ---
id | ID of the retention policy to be deleted | Yes
sid | System ID | Optional

### Response

Status code, Status string

#### Parameters


### Examples

#### Sample Request

```
DELETE /api/retention/policy/3/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

```
200 Success
```

Failed retention policy deletion will return HTTP Status 500 with a result object with an error message and KB link.
