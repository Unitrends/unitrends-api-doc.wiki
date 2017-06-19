# (GET)/reports/rdr_summary

## Description

Get a summary of RDR reports for a single system

## Request

### Syntax

```
GET /api/reports/rdr_summary/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
sid={system ID} |  Run reports for the specified system only | /api/reports/rdr_summary/?sid=1


### Response

200 success

#### Parameters
Index | Value | Type | Returned
--- | --- | --- | ---
Compliance | compliance summary stats | array | always
recovery_assurance | recovery assurance summary stats | array | always

### Compliance Array
Index | Value | Type | Returned
--- | --- | --- | ---
compliance_failed | number of failed | long | always
compliance_ok | number of successful | long | always
ok_percent | percent of successful runs (null when no runs are returned) | long | always
rpo_failed | | long | always
rto_failed | | long | always
$type | not used (internal RDR variable) | string | always

### recovery_assurance array
Index | Value | Type | Returned
--- | --- | --- | ---
failed | number of failed runs | long | always
warning | number of warning runs | long | always
successful | number of successful runs | long | always
success_percent | percent of successful runs (null when no runs are returned) | long | always

### Examples

#### Sample Request

```
GET /api/reports/rdr_summary
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

```
{
    "compliance": {
        "$type": "System.Dynamic.ExpandoObject, System.Core",
        "compliance_failed": 1,
        "compliance_ok": 1,
        "ok_percent": 50,
        "rpo_failed": 1,
        "rto_failed": 1
    },
    "recovery_assurance": {
        "failed": 1,
        "success_percent": 33.333333333333,
        "successful": 1,
        "warning": 1
    },
    "target_name": "ueb5-15",
    "timestamp": 1485985139
}
```