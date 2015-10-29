# (PUT)/backups

## Description

Starts a backup for the specified client(s) or instance

## Request

### Syntax

```
PUT /api/backups/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
backup_type | The type of backup to start | string | yes
- | Full, Differential, Incremental, Transaction (if supported by application), nicely formatted (first letter capitalized) |
client_id | Client ID | long | optional (this or instances required)
instances | List of app instance ID's of backup items | array of longs | optional (this or client_id required)
clients | List of file-level clients to backup | array | optional (this or client_id or instances required)
 - | id | long | yes
 - | verify | string | optional (default = none)
 - | excl_list | array of strings | optional
 - | incl_list | array of strings | optional
 - | priority | long | optional
storage | storage name | string | optional (if not present, backs up to storage with default device)
verify | string | optional (if not present, set to inline)
 - | none |
 - | inline |
* excl_list | List of filenames/patterns to exclude | array of strings | optional (disallowed for BareMetal)
* metanames | List of special exclusion keywords | array of strings | optional (disallowed for BareMetal)
* incl_list | List of filenames/patterns to include | array of strings | optional (required for selective and master, disallowed for other types)

* NOTE:  Parameters marked with an asterisk are not available in phase 1

## Response

### Parameters

Name | Description | Type
--- | --- | --- 
job_id | id of the job started (-1 for failure) | long
client_id | id of the client associated with the job (if client id was specified in input) | long
instance | id of the instance associated with the job (if instances were specified in input) | long
message | if job id is -1, a message will be included specifying the error | string
host_name | name of host (for VMs) | string
instance_name | name of instance | string

## Examples

### Sample Requests

```
PUT /api/backups/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
    "instances": [ 5 ],
    "backup_type": "Full",
    "storage": "internal",
    "verify_level": "inline"
}
```

### Sample Response

Successfully started a new backup job, and its job id is  827:

HTTP Status: 201 (Created)

Result Object:
```
{
   "result": [
       {
           "job_id": 827,
           "instance": 5,
           "host_name": "HyperV",
           "instance_name": "MyHyperVInstance"
       }
   ]
}
```

### Sample Multi-Client File-Level Backup
```
PUT /api/backups/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
  "backup_type":"Master",
  "clients":[
  {
   "id":9,
   "verify":"inline",
   "excl_list":["C:/users/public/", "C:/users/administrator/*.log"],
   "priority":300
  },
  {
   "id":10,
   "verify":"none",
   "excl_list":["C:/users/public/", "C:/users/administrator/*.log"],
   "priority":500
  },
  {
   "id":12,
   "verify":"inline",
   "excl_list":["C:/users/public/", "C:/users/administrator/*.log"],
   "priority":400
  }
  ]
}
```

### Sample Response

HTTP Status: 201 (Created)

Result Object:
```
{
"0":
{"client_name":"Exch13-1",
"job_id":1775
},

"1":
{
"client_name":"WinExch2003",
"job_id":1776
},

"2":
{
"client_name":"Win2008SBS",
"job_id":1777
},

"timestamp":1439809070
}
```