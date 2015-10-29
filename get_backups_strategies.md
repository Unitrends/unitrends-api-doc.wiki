# (GET)/backups/strategies/{app_id}

## Description

Returns the backup strategies associated with a specific application type as specified by its application id.

## Request

### Syntax

```
GET /api/backups/strategies/{app_id}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
&isNAS= | If the client is a NAS (defaults to false, if true, app id must be 1, ignored otherwise) | Boolean | Optional 

## Response

An array of supported strategies and array of on demand types is returned

### Parameters


Index | Value | Type | Returned
--- | --- | --- | ---
strategies | array of strategies | array | always
--- | name | name of strategy | string
--- | backup_types | array of string backup types associated with the strategy | array of strings
on_demand | array of string backup types for supported for on demand backups | array of strings | always


## Examples

### Sample Request

```
GET /api/backups/strategies/5
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```
{
  "strategies": [
    {
      "name": "Fulls",
      "backup_types": [
        "Full"
      ]
    },
    {
      "name": "Fulls and Incrementals",
      "backup_types": [
        "Full",
        "Incremental"
      ]
    },
    {
      "name": "Fulls and Differentials",
      "backup_types": [
        "Full",
        "Differential"
      ]
    }
  ],
  "on_demand": [
     "Full",
     "Incremental",
     "Differential"
  ],
  "timestamp": 1434397686
}
```