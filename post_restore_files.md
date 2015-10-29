# (POST)/restore/files

## Description

Prepares a backup for file-level recovery (FLR).  This API determines the type of application and will call the associated BPL API to do the FLR, either bp_backup_mount for Exchange, or bp_create_disk_image for VMware or Hyper-V, or bp_create_application_share for Oracle or SharePoint.

## Request

### Syntax

```
POST /api/restore/files/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
sid | On the URL, system ID for the system on which we want to start the restore | long | yes
backup_id | backup id to be restored | long | yes
related | flag when set to 1 gets the related backups when set to 0 restores only the specified backup, default gets the related backups | long (1/0) | optional
path | pathname to which files should be restored, or "" | string | optional, applicable for SharePoint or Oracle


## Response

### Parameters

## Examples

### Sample Request

```
POST /api/restore/files/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
         "backup_id": 342
}
```

### Sample Response

```
HTTP 201 (Created) on success

```