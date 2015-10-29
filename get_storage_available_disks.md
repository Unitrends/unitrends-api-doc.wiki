# (GET)/storage/available-disks

## Description

Gets the list of internal disks that have been attached to the appliance but are not currently part of any storage (or storage LVM), so are available to be added to the system.  They may be added to an existing storage LVM (expanding it), or to create a new storage.  For initial deployment, we use this API to get the attached disks and create a new storage for this storage.  The output of this API may be used to construct the disk information for the [(POST)/storage](post_storage) and [(PUT)/storage](put_storage) APIs when adding or modifying storage.


## Request

### Syntax

```
GET /api/storage/available-disks/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

If the user does not specify the system id, _sid_, on the URL, all systems' available disks are returned; otherwise the available disks for the specified system are returned.  An empty array will be returned for any system with no available attached disks.

## Response

200 success with array of disk information as follows:

#### Attached Disk information

Index | Value | Type | Returned
--- | --- | --- | ---
system_id | system id | int | always
sname | system name | string | always
name | device name, e.g., "/dev/sdc" | string | always
uuid | UUID of disk volume group name | string | if a filesystem is present
partitioned | is this disk partitioned | boolean | always
filesystem | does this disk have a filesystem | boolean | always
mb_size | size of the disk in MB, e.g., 100 | long | always

### Parameters

## Examples

### Sample Request

```
GET /api/storage/available-disks/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response 1

```

    {
        "attached_disks": [
             {
               "system_id" : 1,
               "sname" : "UnitrendsSystem",
               "name": "/dev/sdc",
               "uuid": "c33610e3-b100-4bad-9345-b5533f258e30",
               "partitioned": true,
               "filesystem": true,
               "mb_size": 10240
             },
             {
               "system_id" : 1,
               "sname" : "UnitrendsSystem",
               "name": "/dev/sdd",
               "uuid": "",
               "partitioned": false,
               "filesystem": false,
               "mb_size": 20480
             }
        ]
    }

```

