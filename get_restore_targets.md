# (GET)/restore/targets

## Description

Given an instance id or backup id, return the valid restore targets, depending on application type.  An instance id of 0 may be specified, which returns all of the targets for every application type

* Exchange - gets the database name from the backup id, gets client id from instance id, and returns name (of database), and status of potential restore target Exchange servers

* VMware - returns the name, uuid, datastores, and other information about the target ESX hosts

* Hyper-V - returns the name, client id, datastores, and other information about the target Hyper-V servers 

* Oracle - returns the client id, client name and instance id; returns an empty array in case of replicated backups

* SharePoint - returns the client id, client name, instance id, app id and app name if SharePoint is a single server type; returns an empty array if multi server farm(full restore not supported on multi-server farm); returns an empty array in case of replicated backups

* SQL - returns the client id, client name, database name, whether the database is a system database and list of instances on that server.

* File-level backups - returns client id, client name and os type

## Request

### Syntax

```
GET /api/restore/targets/?sid={sid}&instance_id={instance_id}&backup_id={backup_id}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
backup_id | a string of one or more backup ids to restore | string | required
instance_id | the restore instance_id | long | optional
type | type of HyperV restore | string | optional
- | ir - Instant Recovery |
- | restore - full Recovery |
target | HyperV restore target | string | optional
- | original - return original host only |
replicated | whether the backup is replicated or not | 1 for replicated; 0 for not | optional
client_id | applicable in case of Exchange when restoring to alternate Exchange servers | long | optional

### Response

200 success

#### Parameters

Returns an array of possible restore targets, with each target defined as follows:

Index | Value | Type | Returned
--- | --- | --- | ---
id | target id/uuid | string | always
name | target name | string | always
hyperv | array of information specific to Hyper-V targets | array | depends on application
vmware | array of information specific to vmware targets | array | depends on application
exchange | array of information specific to exchange targets | array | depends on application

**For the Hyper-V information:**

Index | Value | Type | Returned
--- | --- | --- | ---
datastores | array of datastore information | array of arrays | if available
- | name | datastore name | string
- | mb_size | datastore size | long
- | mb_free | free space on datastore | long
capabilities | array of host capabilities | array (object) | if available
- | is_cluster | the server is a Hyper-V cluster | boolean
- | supports_wir | supports Windows IR | boolean
- | supports_efi | supports EFI BIOS | boolean
- | supports_2tb_plus_drives | supports > 2TB disks | boolean

**For the VMware information:**

Index | Value | Type | Returned
--- | --- | --- | ---
parent_id | UUID of the vCenter to which ESX belongs | string | always
datastores | array of datastore information | array of arrays | always
- | name | datastore name | string
- | mb_size | datastore size | long
- | mb_free | free space on datastore | long
- | datastore_identifier | datastore's MoRef (identifier) | string
capabilities | array of host capabilities | array (object) | always
- | supports_wir | supports Windows IR | boolean
- | supports_efi | supports EFI BIOS | boolean
- | supports_2tb_plus_drives | supports vmdks > 2TB | boolean
- | supports_vmware_restore| supports VMware restore | boolean

**For the Exchange information:**

Index | Value | Type | Returned
--- | --- | --- | ---
name | database name | string | always
mounted | database is mounted or not | boolean | always
writable | database is writable or not | boolean | always
recovery | recovery area | boolean | always

**For the Oracle information:**

Index | Value | Type | Returned
--- | --- | --- | ---
instance_id | Instance ID | long | always
client_id | Client ID | long | always
client_name | Client name | string | always

**For the SharePoint information:**

Index | Value | Type | Returned
--- | --- | --- | ---
instance_id | Instance ID | long | always
client_id | Client ID | long | always
client_name | Client name | string | always
app_id | Application ID | long | always
app_name | Application name | string | always

**For the SQL information:**

Index | Value | Type | Returned
--- | --- | --- | ---
client_id | Client ID | long | always
client_name | Client name | string | always
database | Database name | string | always
system_db | Whether the database is a system database or not | boolean | always
target_path | Whether target path can be specified or not | boolean | only when the backup is a replicated differential or transaction log backup
instances | array of information about instances on the server | always
pit_start_time | earliest available time for point in time restore | long | only if SQL transaction log
pit_end_time | latest available time for point in time restore | long | only if SQL transaction log

instances array contains:

Index | Value | Type | Returned
--- | --- | --- | ---
instance_name | Name of the instance | string | always
is_running | Whether the instance is running or not | boolean | always

**For the file-level backups:**

Index | Value | Type | Returned
--- | --- | --- | ---
client_id | Client ID | long | always
client_name | Client name | string | always
client_os | Client OS name | string | always

### Example

```
GET /api/restore/targets/?sid=1&instance_id=15
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

```

{
  "targets": [
    {
      "id": 4,
      "name": "HVSVR2008R2",
      "capabilities": {
        "is_cluster": false,
        "supports_wir": false,
        "supports_efi": false,
        "supports_2tb_plus_drives": false
      }
    },
    {
      "id": 13,
      "name": "HyperVServerNode153",
      "capabilities": {
        "is_cluster": false,
        "supports_wir": false,
        "supports_efi": false,
        "supports_2tb_plus_drives": false
      }
    },
    {
      "id": 14,
      "name": "HyperVCluster157",
      "capabilities": {
        "is_cluster": true,
        "supports_wir": false,
        "supports_efi": false,
        "supports_2tb_plus_drives": false
      }
    },
    {
      "id": 10,
      "name": "HyperVServerNode152",
      "capabilities": {
        "is_cluster": false,
        "supports_wir": false,
        "supports_efi": false,
        "supports_2tb_plus_drives": false
      }
    },
    {
      "id": 11,
      "name": "HyperVServerNode151",
      "capabilities": {
        "is_cluster": false,
        "supports_wir": false,
        "supports_efi": false,
        "supports_2tb_plus_drives": false
      }
    },
    {
      "id": "49434d53-0200-909a-2500-9a902500e3ce",
      "name": "localhost.immed-sbs.local",
      "datastores": [
        {
          "name": "datastore1 (2)",
          "mb_size": 948736,
          "mb_used": 0,
          "mb_free": 724191
        },
        {
          "name": "datastore2 (2)",
          "mb_size": 953600,
          "mb_used": 0,
          "mb_free": 952625
        },
        {
          "name": "datastore3 (2)",
          "mb_size": 11443968,
          "mb_used": 0,
          "mb_free": 7853702
        }
      ],
      "capabilities": {
        "supports_wir": true,
        "supports_efi": true,
        "supports_2tb_plus_drives": false,
        "supports_vmware_restore": true
      }
    }
  ],
  "timestamp": 1418849023
}

```