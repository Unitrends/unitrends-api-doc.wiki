# (PUT)/credentials/{id}

## Description

Updates the credential entry, specified by its credential id.

## Request

### Syntax

```
PUT /api/credentials/{id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The body of the request contains the credentials object.

Name | Description | Type | Required
--- | --- | --- | ---
username | credential username | string | false
password | credential password| string | false
is_default | use this as the default credentials or not | boolean | false
- | if not specified, is assumed to be false (not the default credentials) |
display_name | the display name for this credential | string | false
domain | domain for this credential | string | false

## Response

### Parameters

## Examples

### Sample Request

```
PUT /api/credentials/2/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
      "is_default": true
}

```

### Sample Response

```
HTTP 200 (OK) on success

```

Failure to update  the credentials will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)