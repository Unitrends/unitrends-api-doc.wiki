# (GET)/replicas/max_recovery_points

## Description

Given an appliance, returns the maximum length of a snapshot chain that can be configured by a user, for each supported hypervisor type. If system ID isn't passed, the local system's info is returned.

## Request

### Syntax

```
GET /api/replicas/max_recovery_points/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
&sid=<sid> | returns max number of recovery points for specified system id only | GET /api/replicas/max_recovery_points/?sid=1

## Response

200 success

### Parameters

Returns an array of arrays, recovery_points, which includes the hypervisor type and the associated max number of recovery points.  This includes:

Index | Value | Type | Returned
--- | --- | --- | ---
hypervisor_type | type of hypervisor | string | always
max_recovery_points | maximum number of recovery points for that hypervisor type | long | always

## Examples

### Sample Request

```
GET /api/replicas/max_recovery_points/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```

{
    "system_id": 1,
    "system_name": "CentOS6-test",
    "recovery_points": [
      {
         "hypervisor_type": "VMware host",
         "max_recovery_points": 31
      }
    ]
}

```