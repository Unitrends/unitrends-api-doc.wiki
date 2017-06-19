# (PUT)/replicas/live/{action}/{id}

## Description

Performs the specified live action on the replica by id.  Valid actions are _start_ and _stop_ to start and stop live mode.

## Request

### Syntax

```
PUT /api/replicas/live/{action}/{id}
PUT /api/replicas/live/start/{id}
PUT /api/replicas/live/stop/{id}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

One replica ID must be specified  

Name | Description | Type | Required
--- | --- | --- | ---  
recovery_point | identifier for the point-in-time recovery point chosen | string | required if action is start; otherwise NULL  

## Response

200 success

### Parameters

None.

## Examples

### Sample Request

```
PUT /api/replicas/live/start/12/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
    "recovery_point": "522-snapshot-1"
}

```

### Sample Response


HTTP Status: 200 (OK)


Failure to start or stop live mode for the replica will return HTTP Status 500 with a result object with an error message