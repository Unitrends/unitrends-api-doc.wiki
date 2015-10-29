# /backups/latest

Given a list of instance IDs, returns the most recent backup for the instance


## Resource URL

https://{applianceaddress}/api/backups/latest

## Request

### Syntax

```
GET /api/backups/related/?sid={sid}&iid={instance list}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
sid | On URL, system id of the system on which the latest backups are to be returned | long | Yes
iid={iid list} | On URL, instance ids for which the latest backups are to be returned | comma-separated list of long | No


## Response

The API will return a list of the protected assets and the most recent backups for those assets.


### Parameters

Name | Description | Type | Returned
--- | --- | --- | ---
instance_id | instance id | long | always
backup_id| backup ID | long | always
type | backup type, nicely formatted | string | always
start_date | backup start time, nicely formatted | string | always
application | application name | string | always, may be "file-level"
result | string result, "Success", "Warning", "Failure" | string | always
replicated | the backup is replicated (1) or not (0) | long | always

## Examples

### Sample Request

```
GET /api/backups/latest/?sid=1&iid=189,190
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

```
{
    “data”: [
            {
                 “instance_id”: 189,
                 “backup”: {
                         “id”: 203048,
                         “application”: “VMware”,
                         “type”: “full”,
                         “date”: “Jan 29,2015  09:45:54 am,
                         “elapsed”: “10:18”,
                        “complete”: true,
                         “result”: “Success”,
                         “encrypted”: false,
                         “replicated”: false,
                     …
                 }
           }
    ]
}

```


Failure in getting latest backups will return HTTP Status 500 with a result object with an error message and KB link.
