# (GET)/replicas/{id}/recovery_points

## Description

Gets the information of replica.

## Request

### Syntax

```
GET /api/replicas/{id}/recovery_points/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Filter | Description | Example
---- | ---- | ----
?sid={sid} | return the replica information on {sid} | GET /api/replicas/3/recovery_points/?sid=1

## Response

200 success

### Parameters

The information about replica recovery points includes an array, 'recovery_points' of associative arrays with the snapshot info as follows:

Index | Value | Type | Returned
--- | --- | --- | ---
snap_id | id of the snapshot | string | always
is_guard | whether this is the guard | boolean | always
backup_id | id of the backup that was restored into this snapshot | int | always
timestamp | start time of the backup that was restored into this snapshot | string | always
backup_type | type of the backup that was restored into this snapshot | string | always
certified | indicates RDR certification of the recovery point | int | if set
## Example

### Sample Request

```
GET /api/replicas/3/recovery_points/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

```
{
  "recovery_points": [
    {
      "snap_id": "522-snapshot-3",
      "backup_id": 1967,
      "backup_type": "vmware full",
      "is_guard": false,
      "certified": 1,
      "timestamp": "10/28/2016 04:00:39 am"
    },
    {
      "snap_id": "522-snapshot-4",
      "backup_id": 1967,
      "backup_type": "vmware full",
      "is_guard": true,
      "certified": 1,
      "timestamp": "10/28/2016 04:00:39 am"
    }
  ],
  "timestamp": 1494361759
}



```