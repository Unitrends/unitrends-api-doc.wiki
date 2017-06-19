# (PUT)/replicas/audit/{action}/{id}

## Description

Performs the specified audit action on the replica by id.  Valid actions are _start_ and _stop_ to start and stop audit.

## Request

### Syntax

```
PUT /api/replicas/audit/{action}/{id}
PUT /api/replicas/audit/start/{id}
PUT /api/replicas/audit/stop/{id}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

One replica ID must be specified  

Name | Description | Type | Required
--- | --- | --- | ---  
powerOn | true to power on replica | boolean | optional; defaults to true
recovery_point | identifier for the point-in-time recovery point chosen | string | required if action is start; otherwise NULL  

## Response

200 success

### Parameters

None.

## Examples

### Sample Request

```
PUT /api/replicas/audit/start/12/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
    "recovery_point": ""522-snapshot-3",
    "powerOn": false

```

### Sample Response


HTTP Status: 200 (OK)


Failure to start or stop audit mode for the replica will return HTTP Status 500 with a result object with an error message