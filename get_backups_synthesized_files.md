# (GET)/backups/synthesized-files/{id}/?sid={sid}

## Description

Get a list of files from the synthesis group of the specified backup at the specified location.  The user must specify a particular system on which the backup is located.

If the user specifies the _flat_ option no start directory is required.  This allows the user to page through a list of files in a backup rather than a hierarchical display of files in a subdirectory.  The _start_ and _count_ options still apply.

## Request

### Syntax

```
GET /api/backups/synthesized-files/{id}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Required
--- | --- | :---:
&dir= | directory to start with in retrieving file information | string | optional (not needed to get top/volume level or if _flat_)
&last= | name of last item obtained for this directory | string | optional
&count= | number of entries to be returned | long | always (0 if all files)
&flat | if flat, return files starting at the beginning for _count_ units | boolean | optional (defaults to false)

## Response


### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
id | file id | string | always
directory | full path of directory | string | always (blank for volume types)
name | file or subdirectory kname | string | always (unix volume name will be a '@@@:' token
type | one of "volume", "directory", or "file" | string | always
branch | the directory or volume has a subdirectory/branch | boolean | if a directory or volume


## Examples

### Sample Request

```
GET /api/backups/synthesized-files/238/?sid=1&id=3&dir="@@@:"
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```
{
    "start": 1,
    "count": 4,
    "total": 4,
    "data": [
        {
            "directory": "@@@:/",
            "name": "backups/",
            "id": "@@@:/backups/",
            "type": "directory",
            "isBranch": true
        },
        {
            "directory": "@@@:/",
            "name": "backups/",
            "id": "@@@:/bin/",
            "type": "directory",
            "isBranch": true
        },
        {
            "directory": "@@@:/",
            "name": "backups/",
            "id": "@@@:/boot/",
            "type": "directory",
            "isBranch": true
        },
        {
            "directory": "@@@:/",
            "name": ".autofsck",
            "id": "@@@:/.autofsck",
            "type": "file",
            "isBranch": false
        }
    ]
}

```
