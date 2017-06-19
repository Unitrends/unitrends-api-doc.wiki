# (PUT)/psa/config/{config_id}

## Description

Modifies the PSA tool's configuration. 

## Request

### Syntax

```
PUT /api/psa/config/{config_id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

ID of the PSA configuration being modified needs to be passed in the URL.

Name | Description | Type | Required
--- | --- | --- | ---
psa_tool_id | valid PSA tool ID | long | yes
url | URL to connect to the PSA tool | string | yes
company_id | tool-specific identity for the source of the ticket | string | yes
credential_id | valid credential ID | long | if associating an existing credential
credentials | array of credential information when creating a new credential and associating that with the PSA tool | array | if associating new credentials

'credentials' array contains:

Name | Description | Type | Required
--- | --- | --- | ---
username | username of the credentials | string | yes
password | password of the credentials | string | yes
domain | domain of the credentials | string | optional
display_name | user-defined name associated with this credential | string | yes


## Response

200 OK

## Examples

### Sample Request

```
PUT /api/psa/config/5/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

```
{
    "psa_tool_id": 1,
    "url": "connectwise.co",
    "company_id": "testing",
    "credential_id": 48
}
```


### Sample Response

HTTP Status: 200 (OK)

Result Object:
```
{
  "result": [
    {
      "code": "0"
    }
  ]
}

```
