# (GET)/storage/d2d/{id}

## Description

Gets the D2D (backup) storage information for a specified system.  If no system id is specified, information for the local system is retrieved.

## Request

### Syntax

```
GET /api/storage/d2d/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters


## Response

200 success

### Parameters

The API returns an array of storage information, where each storage entry is defined as follows:

Index | Value | Type | Returned
--- | --- | --- | ---
low| minimum amount of space allowed in GB | float | always
high| maximum amount of space allowed in GB | float or "INF" | always
allowed| amount of space allowed in GB | float| always
existing| amount of space currently allocated in GB | float| always
licensed| amount of space allowed per license in GB | float or "INF" | always
hardware| amount of hardware/disk space allowed in GB | float | always

## Examples

### Sample Request

```
GET /api/storage/d2d/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

```

{
    "d2d storage": {
        "low": 0,
        "high": 855.682251,
        "allowed": 900,
        "existing": 811.099998,
        "licensed": "INF",
        "hardware": 856.682251
    },
    "timestamp": 1423144608
}

```