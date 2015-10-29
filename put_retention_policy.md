# (PUT)/retention/policy/{id}

## Description

Modifies the retention policy specified by 'id'.

## Request

### Syntax

```
PUT /api/retention/policy/{id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
{id} | ID of the policy to be modified | int | always
name | policy name | string | optional
days | number of days to retain the backups | int | optional, may be -1 (keep forever)
weeks | number of weekly backups to retain | int | optional, may be -1 (keep forever)
months | number of monthly backups to retain | int | optional, may be -1 (keep forever)
years | number of yearly backups to retain | int | optional, may be -1 (keep forever)
is_default | system's default policy | boolean | optional
sid | System ID | int | optional

### Response

Status code, Status string

#### Parameters


### Examples

#### Sample Request

```
PUT /api/retention/policy/3/?sid=2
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

#### Sample Response

```
200 Success
```

Failed retention policy modification will return HTTP Status 500 with a result object with an error message and KB link.
