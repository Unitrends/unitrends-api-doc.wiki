# (POST)/restore/multiple

## Description

Restores a group of backups to the specified target.  In 9.1, SQL Multiple Restore is supported, back to the original location.

## Request

### Syntax

```
POST /api/restore/multiple/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
sid | On the URL, system ID for the system on which we want to start the restore | long | yes
instance_name | the instance name on the SQL server | string | yes
database_name | database to restore | string | yes
type | backup type | string | yes
date | backup date | date string | yes
client_id | backup client ID | long | yes
backup_id | backup ID | long | yes
app_type | application type | string | yes (for SQL, both 'sql' and 'SQL Server' are valid


## Response

### Parameters

## Examples

### Sample Request

```
POST /api/restore/multiple/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
    "backups":[
        {
            "instance_name":"CAMPBELL2008R2\\BKUPEXEC",
            "database_name":"BEDB-noconflicts?",
            "size":"4 MB",
            "type":"Differential",
            "date":"07/07/2016 03:02:30 am",
            "client_id":34,
            "backup_id":9748,
            "app_type":"SQL Server"
        },
        {
            "instance_name":"CAMPBELL2008R2\\BKUPEXEC",
            "database_name":"BEDB-noconflicts?",
            "size":"14 MB",
            "type":"Full",
            "date":"07/08/2016 03:03:41 am",
            "client_id":34,
            "backup_id":9807,
            "app_type":"SQL Server"
        }
    ]
}
```

### Sample Response

Successfully started a new multiple restore job, and its job ids are 10157, 10158, and 10159.

HTTP Status: 201 (Created)

Result Object:
```
{
  "id": "10157, 10158, 10159",
  "timestamp": 1467982524
}

```
