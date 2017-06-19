# (POST)/backups/target-search

## Description

Starts a search of backups for a protected asset (client, vm, database) from the target on the source, returning a search ID and a time string for the time at which the search was started.  If the system ID is not specified, all systems are searched, or the specified system is searched if a client or instance id is specified.

## Related Resources

[(POST)/backups/search](post_backups_search)


## Request

### Syntax

```
POST /api/backups/target-search/?sid={sid}&cid={cid}
POST /api/backups/target-search/?sid={sid}&iid={iid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The search object is specified as:

Name | Description | Type | Required
--- | --- | --- | ---
cid | on URL, client id for backups we want to search | long | this or iid required
iid | on URL, instance id of instance for which we want to search | long | this or cid required
- | either file-level client instance or instance for a searchable asset, e.g., a VM or database (1) |
name | filename or pattern | string | optional
expression | regular expression search or not | boolean | yes
case | ignore case | boolean | yes
start_date | file start date | long | optional
end_date | file end date | long | optional
start_size | file size minimum, in KB | long | optional
end_size | file size maximum, in KB | long | optional
include | use search criteria to include or exclude files | boolean | optional
client_name | name of client | string | optional
client | array of client details | array | optional

client array contains:

Name | Description | Type | Required
--- | --- | --- | ---
id | client id | long | optional
name | client name | string | optional
remote | whether remote search | boolean | optional
sid | system id | boolean | optional


## Response

### Parameters

## Examples

### Sample Request

```
POST /api/backups/target-search/?sid=1&cid=37
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{    
     "case":true,
     "expression":false,
     "type":"2",
     "client":{
         "name":"Lisa72",
         "id":37,
         "sid":1,
         "remote":true
     },
     "start_size":null,
     "end_size":null,
     "client_name":"Lisa72",
     "id":37,
     "start_date":1463976000,
     "end_date":1464235200
}
```

### Sample Response

Successfully started a new backups search, and its search id is  23 and the search timestr is "20141014093320".

HTTP Status: 201 (Created)

Result Object:
```
{
   "result": [
       {
           "id": 23,
           "timestr": "20141014093320",
           "target_name": "Target1",
           "remote": true
       }
   ]
}

```