# (GET)/psa/tools

## Description

Get information of the psa tools supported on this system

## Request

### Syntax

```
GET /api/psa/tools/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The user may optionally specify sid.

### Response

200 success

### Parameters

data array contains:

Name | Description | Type | Returned
--- | --- | --- | ---
id | PSA tool ID | int | if supported
tool_name | PSA tool name | string | if supported
config | array of configuration information | array | if configured

config array contains:

Name | Description | Type | Returned
--- | --- | --- | ---
config_id | configuration ID | int | always
url | PSA tool's configuration URL | string | always
company_id | PSA tool's company ID | string | always
is_default_tool | whether this tool is the default | boolean | always
credentials_name | name of credentials associated with the PSA tool | string | always
credentials_id | ID of the associated credentials | int | always


### Examples

#### Sample Request

```
GET /api/psa/tools/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response
```
{
  "data": [
    {
      "id": 1,
      "tool_name": "ConnectWise",
      "config": {
        "config_id": 51,
        "url": "staging.connectwisedev.com",
        "company_id": "Unitrends",
        "is_default_tool": false,
        "credentials_name": "psa-creds",
        "credentials_id": 57
      }
    }
  ],
  "timestamp": 1468338940
}


```