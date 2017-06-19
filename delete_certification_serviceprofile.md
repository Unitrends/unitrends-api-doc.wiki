# (DELETE)/certification/serviceprofile/{id}

## Description

Delete the service profile with the specified id.

## Request

### Syntax

```
DELETE /api/certification/serviceprofile/{id}/
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Required
--- | --- | ---
id| The id of the service profile we want to delete | Yes

### Response

Status code, Status string

#### Parameters


### Examples

#### Sample Request

```
DELETE /api/certification/serviceprofile/12/
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

Successful deletion of service profile:

HTTP Status: 200 (OK)

Failed service profile deletion will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)