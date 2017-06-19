# (GET)/backups/target-related

Given a list of remote replicated backup IDs, returns the backups that are related to it. This is run on the source system.  For example, if the user passes in an ID of an incremental backup, the backup ID of this backup and any subsequent incremental backups that were taken after this backup (up to the next full) are returned.  This API is used to help users in knowing which backups will need to be deleted should a backup in the middle of a group be deleted, as defined in [DELETE /backups/{ids}](delete_backups_id).


## Related Resources

[(GET)/backups/related/{ids}](get_backups_related)

[(DELETE)/backups/{ids}](delete_backups_id)

## Request

### Syntax

```
GET /api/backups/target-related/{ids}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
{ids} | On URL, one or more backup IDs for which we want to get the related backups | string | required
- | comma-separated list of ids |
original | include the original list of backup IDs in the return array | string | optional


## Response

The API will return a list of the related backups (and the legal hold status for each) on success.


### Parameters

Name | Description | Type | Returned
--- | --- | --- | ---
id | backup ID | long | always
type | backup type, nicely formatted | string | always
start_date | backup start time, nicely formatted | string | always
application | application name | string | always, may be "file-level"
client | client name | string | always
primary_name | primary instance name | string | always, may be ""
secondary_name | secondary instance name | string | always, may be ""
status | backup status, "Success", "Warning" or "Failure" | string | always
legalhold | this backup is on legal hold or not | boolean | always
gfs_rp_type | type of GFS recovery point | string | always, may be empty
remote | whether its remote backups | boolean | always

## Examples

### Sample Request

```
GET /api/backups/target-related/12561,12450
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

```
{
    "backups": [
        {
            "application": "VMware",
            "client": "vCenter-RRC",
            "id": 12561,
            "legal_hold": false,
            "primary_name": "my_vcenter",
            "secondary_name": "vm-1",
            "start_date": "11/04/2015  8:52 pm",
            "status": "Success",
            "type": "Incremental",
            "remote":true
        },
        {
            "application": "VMware",
            "client": "vCenter-RRC",
            "id": 12562,
            "legal_hold": false,
            "primary_name": "my_vcenter",
            "secondary_name": "vm-1",
            "start_date": "11/05/2015  8:52 pm",
            "status": "Success",
            "type": "Incremental",
            "remote": true
        },
        {
            "application": "file-level",
            "client": "linux-client",
            "id": 12540,
            "legal_hold": false,
            "primary_name": "",
            "secondary_name": "",
            "start_date": "11/04/2015  9:07 pm",
            "status": "Success",
            "type": "Full",
            "remote": true
        }
    ]
}


```


Failure in getting related backups will return HTTP Status 500 with a result object with an error message and KB link.

