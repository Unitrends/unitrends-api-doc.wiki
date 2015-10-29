# (PUT)/retention/{id}

## Description

Modifies a retention policy by id.

## Request

### Syntax

```
PUT /api/retention/3/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The id of the policy must be specified as part of the URL.  The body of the request contains the policy object, with one or more of the fields to be modified:

Name | Description | Type | Required
--- | --- | --- | ---
name | name of policy | string | optional
chains | number of chains to keep for backup groups | int | optional
keep_recent | number of most recent backups to keep | int | optional
keep_days | number of daily backups to keep | int | optional
keep_weeks | number of weekly backups to keep  | int | optional
keep_months | number of monthly backups to keep | int | optional
keep_years | number of yearly backups to keep | int | optional
is_default | is the default policy or not | boolean | optional
privilege | future, ability to limit policies to privilege levels | string | optional

## Response

### Parameters

## Examples

### Sample Request

```
PUT /api/retention/3?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```
```
   {
       "chains": 2,
       "keep_days": 7,
       "keep_months": 2,
       "keep_recent": 2,
       "keep_weeks": 1,
       "keep_years": 4
   }

```

### Sample Response


HTTP Status: 200 (OK)

Failed retention policy modification will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
