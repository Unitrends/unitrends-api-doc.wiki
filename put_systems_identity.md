# (PUT)/systems/identity

## Description

Sets identity of system. The types of identities can be backup system(DPU), Managed System(MDPU), Vault(DPV) and cross-vault (DPXV).


## Request

### Syntax

```
PUT /api/systems/identity
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
identity | identity of system in string format | string | always


## Response

The API returns either success (HTTP: OK) or fails with status 500 and an error code and message.

### Parameters

## Examples

### Sample Request

```
PUT api/systems/identity
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

data passed in:

```
{
   "identity": "DPU"
}
```

### Sample Response

HTTP Status: 200 (OK)



Failed identity API call will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)