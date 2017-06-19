# (POST)/psa/config

## Description

Adds the PSA tool's configuration. 

Only one configuration is allowed per tool.

## Request

### Syntax

```
POST /api/psa/config/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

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

201 Created

## Examples

### Sample Request

```
POST /api/psa/config/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

```
{
    {
    "psa_tool_id": 1,
    "url": "connectwise.come",
    "company_id": "test",
    "credentials": {
        "username": "testing123",
        "password": "testing",
        "domain": "test",
        "display_name": "testing123"
    }
}
```


### Sample Response

HTTP Status: 201 (Created)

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
