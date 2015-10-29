# (POST)/restore/archive/files

## Description

Restores files from one or more archived backups to the system, creating a restored selective backup.  The selective backup may either be associated with an existing instance or a new instance created.   If the _restore_backup_ parameter is true, the selective backup is automatically restored to the associated instance.

## Request

### Syntax

```
POST /api/restore/archive/files/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
sid | On the URL, system ID for the system on which we want to start the restore | long | yes
archive_ids | a string of the archive_ids to restore | string | yes
storage | id of the storage onto which the restored archive is created | string | no
- | defaults to the primary/internal storage
association | the method to use to associate the restored archive | string | yes
- | instance - associates with an existing application instance
- | client - associates with an existing client
- | default - associates with the app instance of the archive, will fail if an imported archive
- | dr - associates with an instance if exists, creates one if it does not exist
- | grandclient - restores of deduplicated archives for replication seeding
instance_id | the association instance_id | long | optional
- | if a client and a file-level backup, the instance_id for the "file-level" application |
- | if not present, restore to original instance_id
- | only used for 'instance' and 'client' associations
inclusions | an array of filenames to include in the restore | array of strings | yes
exclusions | an array of filenames to exclude from the restore | array of strings | yes
check_media | whether to check if the archive media is connected before attempting restore | boolean | optional


## Response

### Parameters

## Examples

### Sample Request

```
POST /api/restore/archive/files/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
       "archive_ids": "374",
       "association": "instance",
       "instance_id": 242,
       "inclusions": [
               "c:/users/fred/*"
       ]
       "exclusions": []
       "restore_backup": true
}
```

### Sample Response

Successfully started a new restore job, and its job id is 828.

HTTP Status: 201 (Created)

Result Object:
```
{
   "result": [
       {
           "id": "828"
       }
   ]
}

```