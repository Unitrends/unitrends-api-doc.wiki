# (POST)/backups/multiple/{app_type}

## Description

Retrieves a list of application backups to restore. 

## Request

### Syntax

```
POST /api/backups/multiple/sql/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters



Name | Description | Type | Required
--- | --- | --- | ---
app_type| on URL, application type on which to perform multiple restore | string | required
backup_ids| comma delimited list of backup ids | long | required


## Response

### Parameters

## Examples

### Sample Request

```
POST /api/backups/multiple/sql
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
    "backup_ids" : "9809,9685,9684,9682,9678,9668,9808,9677,9667,9723,9724"
}
```

### Sample Response

Successfully processed restore candidates.  Valid backups will be returned in the 'valid' array.  For SQL, system databases must be restored individually.  These backups will be returned in the 'systemDBs' array.  Finally, any conflicting backups, which are those with the same instance name and database name, with an earlier timestamp than a matching backup in the valid array, will be returned in the 'invalid' array. 

HTTP Status: 201 (Created)

Result Object:
```
{
    "data": {
        "valid": [
            {
                "app_type": "sql",
                "backup_id": 9677,
                "client_id": 34,
                "type": "Differential",
                "date": "07/05/2016 12:54:36 pm",
                "status": 0,
                "size": 4,
                "instance_id": 1400,
                "app_id": 21,
                "app_name": "SQL Server 2005",
                "instance_name": "CAMPBELL2008R2\\BKUPEXEC",
                "database_name": "funky^%#@#%$%test"
            },
            {
                "app_type": "sql",
                "backup_id": 9808,
                "client_id": 34,
                "type": "Full",
                "date": "07/08/2016 03:04:22 am",
                "status": 0,
                "size": 14,
                "instance_id": 1400,
                "app_id": 21,
                "app_name": "SQL Server 2005",
                "instance_name": "CAMPBELL2008R2\\BKUPEXEC",
                "database_name": "funky^%#@#%$%test"
            },
            {
                "app_type": "sql",
                "backup_id": 9685,
                "client_id": 34,
                "type": "Differential",
                "date": "07/05/2016 01:50:27 pm",
                "status": 0,
                "size": 21,
                "instance_id": 1410,
                "app_id": 21,
                "app_name": "SQL Server 2005",
                "instance_name": "CAMPBELL2008R2\\BKUPEXEC",
                "database_name": "AdventureWorks3"
            },
            {
                "app_type": "sql",
                "backup_id": 9809,
                "client_id": 34,
                "type": "Full",
                "date": "07/08/2016 03:05:33 am",
                "status": 0,
                "size": 214,
                "instance_id": 1410,
                "app_id": 21,
                "app_name": "SQL Server 2005",
                "instance_name": "CAMPBELL2008R2\\BKUPEXEC",
                "database_name": "AdventureWorks3"
            }
        ],
        "systemDBs": [
            {
                "app_type": "sql",
                "backup_id": 9723,
                "client_id": 34,
                "type": "Full",
                "date": "07/06/2016 08:20:10 am",
                "status": 0,
                "size": 5,
                "instance_id": 67,
                "app_id": 21,
                "app_name": "SQL Server 2005",
                "instance_name": "CAMPBELL2008R2\\BKUPEXEC",
                "database_name": "master"
            },
            {
                "app_type": "sql",
                "backup_id": 9724,
                "client_id": 34,
                "type": "Full",
                "date": "07/06/2016 08:20:30 am",
                "status": 0,
                "size": 2,
                "instance_id": 68,
                "app_id": 21,
                "app_name": "SQL Server 2005",
                "instance_name": "CAMPBELL2008R2\\BKUPEXEC",
                "database_name": "model"
            }
        ],
        "invalid": [
            {
                "app_type": "sql",
                "backup_id": 9667,
                "client_id": 34,
                "type": "Full",
                "date": "07/05/2016 12:47:58 pm",
                "status": 0,
                "size": 14,
                "instance_id": 1400,
                "app_id": 21,
                "app_name": "SQL Server 2005",
                "instance_name": "CAMPBELL2008R2\\BKUPEXEC",
                "database_name": "funky^%#@#%$%test"
            },
            {
                "app_type": "sql",
                "backup_id": 9678,
                "client_id": 34,
                "type": "Differential",
                "date": "07/05/2016 12:54:55 pm",
                "status": 0,
                "size": 21,
                "instance_id": 1410,
                "app_id": 21,
                "app_name": "SQL Server 2005",
                "instance_name": "CAMPBELL2008R2\\BKUPEXEC",
                "database_name": "AdventureWorks3"
            },
            {
                "app_type": "sql",
                "backup_id": 9684,
                "client_id": 34,
                "type": "Full",
                "date": "07/05/2016 01:49:34 pm",
                "status": 0,
                "size": 214,
                "instance_id": 1410,
                "app_id": 21,
                "app_name": "SQL Server 2005",
                "instance_name": "CAMPBELL2008R2\\BKUPEXEC",
                "database_name": "AdventureWorks3"
            },
            {
                "app_type": "sql",
                "backup_id": 9682,
                "client_id": 34,
                "type": "Full",
                "date": "07/05/2016 01:10:35 pm",
                "status": 0,
                "size": 214,
                "instance_id": 1410,
                "app_id": 21,
                "app_name": "SQL Server 2005",
                "instance_name": "CAMPBELL2008R2\\BKUPEXEC",
                "database_name": "AdventureWorks3"
            },
            {
                "app_type": "sql",
                "backup_id": 9668,
                "client_id": 34,
                "type": "Full",
                "date": "07/05/2016 12:48:17 pm",
                "status": 0,
                "size": 214,
                "instance_id": 1410,
                "app_id": 21,
                "app_name": "SQL Server 2005",
                "instance_name": "CAMPBELL2008R2\\BKUPEXEC",
                "database_name": "AdventureWorks3"
            }
        ]
    },
    "timestamp": 1467974519
}

```