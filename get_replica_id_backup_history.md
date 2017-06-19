# (GET)/replicas/{id}/backup_history

## Description

Gets the backup information of replica.

## Request

### Syntax

```
GET /api/replicas/{id}/backup_history/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
?sid={sid} | return only the replica on system id {sid} | GET /api/replicas/3/backup_history/?sid=1

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
last | information about last backups that are completely restored | array | if exists
pending | information about backups that are pending restore | array | if exists

Last array includes:

Index | Value | Type | Returned
--- | --- | --- | ---
type | type of backup | string | if exists
id | id of the backup | long | if exists
replica_id | id of replica | long | if exists
replica_name | name of the replica | string | if exists
instance_id | instance ID of the original VM | long | if exists
date | start date | string | if exists
time | start time | string | if exists
size | backup size (in MB) | string | if exists
grandclient | if the original VM was a grandclient | boolean | if exists
system_id | system id of the source if grandclient is true | long | if grandclient is true
system_name | system name of the source if grandclient is true | string | if grandclient is true

Pending array includes:

Index | Value | Type | Returned
--- | --- | --- | ---
type | type of backup | string | if exists
id | id of the backup | long | if exists
replica_id | id of replica | long | if exists
replica_name | name of the replica | string | if exists
instance_id | instance ID of the original VM | long | if exists
date | start date | string | if exists
time | start time | string | if exists
size | backup size (in MB) | string | if exists
currently_running | whether backup is running | boolean | if exists
grandclient | if the original VM was a grandclient | boolean | if exists
system_id | system id of the source if grandclient is true | long | if grandclient is true
system_name | system name of the source if grandclient is true | string | if grandclient is true

If there are no backups that have completed or are pending restores, empty array is returned.

## Example

### Sample Request

```
GET /api/replicas/3/backup_history
GET /api/replicas/3/backup_history/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

```
{
    "last": [
            {
                "type": "Master",
                "id": 9,
                "replica_name": "BoltVTA",
                "date": "08\/29\/2014",
                "time": "05:50:20PM",
                "size": "5602 MB",
                "files": 20789,
                "grandclient": false
            }
    ],
    "pending": [
            {
                "type": "Incremental",
                "id": 10,
                "replica_name": "BoltVTA",
                "date": "08\/29\/2014",
                "time": "07:50:20PM",
                "size": "56 MB",
                "files": 20,
                "grandclient": false           
            }
    ],
    "timestamp": 1416919956
}



```