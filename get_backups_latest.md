# /backups/latest

Given a list of instance IDs, returns the most recent backup for the instance


## Resource URL

https://{applianceaddress}/api/backups/latest

## Request

### Syntax

```
GET /api/backups/latest/?sid={sid}&iid={instance list}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
sid | On URL, system id of the system on which the latest backups are to be returned | long | No
iid={iid list} | On URL, instance ids for which the latest backups are to be returned | comma-separated list of long | Yes
list | if true, calls (POST)/backups api for each iid in iid list | bool | No (defaults to false)
days | gets backups that occur days before the latest backup | long | No (defaults to 0)


## Response

The API will return a list of the protected assets and the most recent backups for those assets.


### Parameters

Name | Description | Type | Returned
--- | --- | --- | ---
backup_id | Backup id | long | always 
start_time_string | formatted string of backup start date/time | string | always
instance_id | Application instance id associated with the backup | long | always 
certified | Set if backup is certified (same as "cert_status" in (POST)/backups/certify) | long | always 


## Examples

For &list=true sample response, see [(POST)/backups](post_backups)  

### Sample Request

```
GET /api/backups/latest/?iid=17,75&sid=34
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

```
{
    "data": [
        {
            "backup_id": 11957,
            "instance_id": 17,
            "start_time_string": "05/04/2016 01:10:14 pm",
            "start_time": 1482835364,
            "certified": 0
        },
        {
            "backup_id": 2736,
            "instance_id": 75,
            "start_time_string": "08/15/2016 02:11:10 pm",
            "start_time": 1483430438,
            "certified": 0
        }
    ],
    "timestamp": 1461772336
}

```
  



Failure in getting latest backups will return HTTP Status 500 with a result object with an error message and KB link.