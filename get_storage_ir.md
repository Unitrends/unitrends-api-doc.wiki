# (GET)/storage/ir/{id}

## Description

Gets the instant recovery storage information for a specified system.  If no system id is specified, information for the local system is retrieved.

## Request

### Syntax

```
GET /api/storage/?sid={sid}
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
licensed| amount of space allowed per license in GB | float or "INF" | always
hardware| amount of hardware/disk space allowed in GB | float | always

## Examples

### Sample Request

```
GET /api/storage/ir/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

```

{
    "ir storage": {
        "low": 0,
        "high": "INF",
        "allowed": 35,
        "licensed": "INF",
        "hardware": 856.682251
    },
    "timestamp": 1420385258
}

```