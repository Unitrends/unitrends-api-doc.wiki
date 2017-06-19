# (GET)/backups/target-search

## Description

Returns results of the backup search by search id and time string from the target on the source.  If the search is still running, the string "running" is returned.  Otherwise, search results are returned.

The search id and time string are are based on the output of [(POST)/backups/target-search](post_backups_target_search).

## Related Resources

[(GET)/backups/search](get_backups_search)

## Request

### Syntax

```
GET /api/backups/target-search/{search id}/?sid={sid}&timestr={time string}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

* search id  - the id of the backup search, from POST /backups/target-search, and

* timestr - the time string, returned from POST /backups/target-search, as seen below:

```
{
   "result": [
       {
           "id": 23,
           "timestr": "20141014093320",
           "target_name":"Target1",
           "remote":true
       }
   ]
}
```

## Response


### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
remote | whether search results are remote | boolean | always
results | array of results | array | always
target_name | system name where the files exist | string | always

results array contains:

Index | Value | Type | Returned
--- | --- | --- | ---
id | file id | string | always
backup_id | id of backup associated with this file | long | always
directory | full path of directory | string | always (blank for volume types)
name | file or subdirectory kname | string | always (unix volume name will be a '@@@:' token
type | one of "volume", "directory", or "file" | string | always
size | file size in KB | long | always
date_string | formatted date of file's last modification | string | always
backup_date | formatted date of the backup time | string | always


## Examples

### Sample Request

```
GET /api/backups/target-search/23/?sid=1&timestr=20141014093320
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

Response if search is still running on the appliance:

```
{
 "results":"running",
 "timestamp":1448043413,
 "target_name":"Target1",
 "remote":true
}

```

Response if search is complete:

```
{
    "results": [
        {
            "id": "23_2",
            "backup_id": 43,
            "directory": "C:/Windows",
            "name": "nodepad.exe",
            "type": "file",
            "size": 3243,
            "date_string":  "Sept 24, 2014  9:24 am",
            "backup_date": "01\/05/2015 05:25:43 am"
        },
        {
            "id": "23_48",
            "backup_id": 48,
            "directory": "C:/Windows",
            "name": "nodepad.exe",
            "type": "file",
            "size": 3824,
            "date_string":  "Sept 29, 2014  9:27 am",
            "backup_date": "01\/10\/2015 10:55:32 am"
        }
    ],
    "remote": true,
    "target_name": "Target1"
}

```
