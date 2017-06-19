# (GET)/replicas/{id}/details

## Description

Gets the information of replica.

## Request

### Syntax

```
GET /api/replicas/{id}/details/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Filter | Description | Example
---- | ---- | ----
?sid={sid} | return the replica information on {sid} | GET /api/replicas/3/details/?sid=1

## Response

200 success

### Parameters

The information about replica 'details' includes:

Index | Value | Type | Returned
--- | --- | --- | ---
replica_id | id of the replica | int | always
instance_id | instance ID of the original VM | int | always
replica_name | name of the replica | string | always
processors | processors information | long | always
memory | memory information | long | always
number_of_snaps | number of recovery points being retained | int | always
last_message | message from the most recent operation | string | always

## Example

### Sample Request

```
GET /api/replicas/3/details/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

```
{
  "system_id": 1,
  "system_name": "CentOS-testing",
  "details": {
    "replica_id": 1,
    "instance_id": 104,
    "replica_ name": "BOLTVTA-1MB_replica",
    "processors": 0,
    "memory": 0,
    "number_of_snaps": 2,
    "last_message": "Last successful VM replica restore completed 2017-05-06 17:29:07-04"
  },
  "timestamp": 1494362136
}



```