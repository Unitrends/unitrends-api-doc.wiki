# (POST)/retention/policy

## Description

Creates a new retention policy

## Request

### Syntax

```
POST /api/retention/policy
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
name | policy name | string | always
days | number of days to retain the backups | int | always, may be -1 (keep forever)
weeks | number of weekly backups to retain | int | always, may be -1 (keep forever)
months | number of monthly backups to retain | int | always, may be -1 (keep forever)
years | number of yearly backups to retain | int | always, may be -1 (keep forever)
is_default | system's default policy | boolean | always
sid | system ID | int | optional

When 'days' is -1, 'weeks', 'months' and 'years' should be 0. When 'weeks' is -1, 'months' and 'years' should be 0. When 'months' is -1, 'years' should be 0.

## Response

201 Created

## Examples

### Sample Request

```
POST /api/retention/policy
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```
```
   {
        "name":"45 days",
        "days":45,
        "weeks":9,
        "months":-1,
        "years":0,
        "is_default":false
    }

```

### Sample Response

HTTP Status: 201 (Created)

Failed policy creation will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
