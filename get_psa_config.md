# (GET)/psa/config

## Description

Get information of the psa tools' configuration

## Request

### Syntax

```
GET /api/psa/config/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The user may optionally specify sid.

### Response

200 success

### Parameters

If a PSA tool has been configured, data array contains the following. If PSA tool hasn't been configured, data will be an empty array

Name | Description | Type | Returned
--- | --- | --- | ---
psa_tool | PSA tool array | array | if configured
id | configuration ID | int | if configured
url | PSA tool's configuration URL | string | if configured
company_id | PSA tool's company ID | string | if configured
is_default_tool | whether this tool is the default | boolean | if configured
credentials | array of associated credentials information | array | if configured

psa_tool array contains:

Name | Description | Type | Returned
--- | --- | --- | ---
psa_tool_id | PSA tool ID | int | if configured
psa_tool_name | PSA tool name | string | if configured

credentials array contains:

Name | Description | Type | Returned
--- | --- | --- | ---
credential_id | ID of the associated credentials | int | if configured
username | user name of the associated credentials | string | if configured
display_name | credentials name | string | if configured
is_default | whether this is the default credentials on the specified system | if configured

### Examples

#### Sample Request

```
GET /api/psa/config/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response
```
{
  ""data": [
    {
      "psa_tool": {
        "psa_tool_id": 1,
        "psa_tool_name": "ConnectWise"
      },
      "id": 51,
      "url": "staging.connectwisedev.com",
      "company_id": "Unitrends",
      "is_default_tool": false,
      "credentials": {
        "credential_id": 57,
        "username": "admin1",
        "display_name": "psa-creds",
        "is_default": false
      }
    }
  ],
  "timestamp": 1468339597
}


```