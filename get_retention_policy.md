# (GET)/retention/policy

## Description

Gets the information related to the retention policy specified by 'id'. If 'id' isn't specified, gets the information of all the retention policies.

## Request

### Syntax

```
GET /api/retention/policy/?sid={sid}
GET /api/retention/policy/{id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Required
---- | ---- | ----
{id} | Policy ID | Optional
sid | return the retention policies on the specified system, if not mentioned specifies the local system's policies | Optional

### Response

200 success

#### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
id | policy ID | long | always
name | name of policy | string | always
days | number of days the backups are to be retained  | long | always, may be 'Forever'
weeks | number of weekly backups to retain | long | always, may be 'Forever'
months | number of monthly backups to retain | long | always, may be 'Forever'
years | number of yearly backups to retain | long | always, may be 'Forever'
is_default | whether default policy or not | boolean | always


### Example

#### Sample Request

```
GET /api/retention/policy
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
             "name": "forever",
             "days": "Forever",
             "weeks": 0,
             "months": 0,
             "years": 0,
             "is_default": true
         },
         {
             "id": 2,
             "name": "45 days",
             "days": 45,
             "weeks": 2,
             "months": 2,
             "years": 1,
             "is_default": false
         }
    ]
}



```