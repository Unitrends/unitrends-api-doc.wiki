# (POST)/encryption/passphrase/?sid={sid}

## Description

Creates encryption passphrase for the first time.

## Request

### Syntax

```
POST /api/encryption/passphrase/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Parameter | Description | Type | Required
--- | --- | --- | ---
new_passphrase | new system passphrase | string | required

## Response

### Parameters

201 (HTTP Created) on success.

## Examples

### Sample Request

```
POST /api/encryption/passphrase/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
     "new_passphrase":  "new_passphrase"
}

```

### Sample Response

HTTP Status: 201 (Created)

Failed encryption changes will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
