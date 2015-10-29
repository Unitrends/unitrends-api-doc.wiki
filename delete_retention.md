# (DELETE)/retention/{id}

## Description

Instance specified by 'id' is disassociated from the retention policy.

## Request

### Syntax

```
DELETE /api/retention/{id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Required
--- | --- | ---
id | ID of the instance which we want to disassociate from policy | Yes
sid | System ID | Optional

### Response

Status code, Status string

#### Parameters


### Examples

#### Sample Request

```
DELETE /api/retention/3/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

```
200 Success
```

Failed retention policy disassociation will return HTTP Status 500 with a result object with an error message and KB link.
