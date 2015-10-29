# (PUT)/credentials/bind/psa/{credential_id}

## Description

Binds the specified credential to the specified PSA tool on the selected system.

## Request

### Syntax

```
PUT /api/credentials/bind/psa/{credential-id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The body of the request contains the credentials object.

Name | Description | Type | Required
--- | --- | --- | ---
psa_id | id of the PSA tool configuration being bound to this credential | long | true

## Response

### Parameters

## Examples

### Sample Request

```
PUT /api/credentials/bind/psa/12/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
      "psa_id": 2
}

```

### Sample Response

```
HTTP 200 (OK) on success

```

Failure to bind the credentials will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)