# (GET)/virtual_clients/{id}/backup_history

## Description

Gets the backup information of WIR virtual client.

## Request

### Syntax

```
GET /api/virtual_clients/{id}/backup_history/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
?sid={sid} | return only the virtual client on system id {sid} | GET /api/virtual_clients/3/backup_history/?sid=1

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
client_name | name of the client | string | if exists
date | start date | string | if exists
time | start time | string | if exists
size | backup size (in MB) | string | if exists
files | number of files | long | if exists
grandclient | if the 'real' client was a grandclient | boolean | if exists in WIR
system_id | system id of the source if grandclient is true | long | if grandclient is true in case of WIR
system_name | system name of the source if grandclient is true | string | if grandclient is true in case of WIR

Pending array includes:

Index | Value | Type | Returned
--- | --- | --- | ---
type | type of backup | string | if exists
id | id of the backup | long | if exists
client_name | name of the client | string | if exists
date | start date | string | if exists
time | start time | string | if exists
size | backup size (in MB) | string | if exists
files | number of files | long | if exists
grandclient | if the 'real' client was a grandclient | boolean | if exists in WIR
system_id | system id of the source if grandclient is true | long | if grandclient is true in case of WIR
system_name | system name of the source if grandclient is true | string | if grandclient is true in case of WIR

If there are no backups that have completed or are pending restores, empty array is returned.

## Example

### Sample Request

```
GET /api/virtual_clients/3/backup_history
GET /api/virtual_clients/3/backup_history/?sid=2
GET /api/virtual_clients/3.wir/backup_history/?sid=2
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
                "client_name": "BoltVTA",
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
                "client_name": "BoltVTA",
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