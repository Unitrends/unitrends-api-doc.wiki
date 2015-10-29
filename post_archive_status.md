# (POST)/archive/status
# (POST)/archive/status/id

## Description

Returns the list of archives given the filters provided.

## Request

### Syntax

```
POST /api/archives/status/?sid={sid}
POST /api/archives/status/{id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
system_id | The system ID for the system for which we want to get archives| long | No
client_id | The ID of the client for which we want to get backups | long | No
instance_id | The ID of the protected instance for which we want to get backups | long | No
type | The backup type or types for which we want to get backups | array of strings | no
start_time_archive | Formatted date/time of the earliest archives to return | string | optional
end_time_archive | Formatted date/time of the latest archives to return | string | optional
start_time_backup | Formatted date/time of the earliest original backup time to return | string | optional
end_time_backup | Formatted date/time of the latest original backup time to return | string | optional
archive_ids | A list of archive IDs to be returned | array | No

## Response

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
id | archive id | long | always
set_id | archive set id | long | always
success | was this archive successful | boolean | always
date | string formatted date/time of when the archive job that contains this backup started | string | always
is_imported |was this archive imported | boolean | always
elapsed | string formatted duration of archive job | string | always
--- | Archived Backup Source Properties | --
client_id | id of client associated with the archive | long | if not imported
instance_id | instance id associated with the archive | long | if not imported
client_name | name of client for this archive | string | always
instance_description | description of archive instance | string | always
os_type_id | client OS id | long | if defined
os_type | client OS string | string | if defined
app_id | application id | long | if defined
app_name | application name | string | if defined, may be "file-level"
-- | Archived Backup Properties | --
orig_backup_id | original backup id | long | always
type | backup type formatted as string based on app type | string | always
- | instead of vmware_full, "Full", with app_name "VMware" |
size | size of backup, in MB | long | always
files | number of files in backup | long | always (1 if an app type)
compressed | indicates if the backup is compressed or not | boolean | always
encrypted | indicates if the backup is encrypted or not | boolean | always
deduplicated | indicates if the backup is deduplicated or not | boolean | always
error_string | if archive failed, informative string | string | always, "" if successful backup
fastseed | indicates if the backup was archived with the fastseed option | boolean | always
vmware_template | indicates if the backup is of a VMware template or not | boolean | always





## Examples

### Sample Request

```
POST /api/archive/status
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```
{
    "status": [
        {
            <status data>
        },
        {
            <status data>
        }
    ]
}

```