# (GET)/backups/target-files/{id}/?sid={sid}

## Description

Get a list of files on the target system from the specified remote replicated backup at the specified location from the source system.

## Related Resources

[(GET)/backups/files/{id}](get_backups_files)

## Request

### Syntax

```
GET /api/backups/target-files/{id}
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
count | number of entries returned | long | always (0 if all files)
data | information related to the files | array | always
remote | whether the file/directory is remote | boolean | always 
target_name | target system name where the files exist | string | always

data array contains:

Index | Value | Type | Returned
--- | --- | --- | ---
id | file id | string | always
directory | full path of directory | string | always (blank for volume types)
name | file or subdirectory name | string | always (unix volume name will be a '@@@:' token
type | one of "volume", "directory", or "file" | string | always
branch | the directory or volume has a subdirectory/branch | boolean | if a directory or volume
size | file size in KB | double | always


## Examples

### Sample Request

```
GET /api/backups/target-files/238/?sid=1&dir="@@@:"
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```
{
    "target_name": "Target1",
    "count": 4,
    "remote": true,
    "data": [
        {
            "directory": "@@@:/",
            "name": "backups/",
            "id": "@@@:/backups/",
            "type": "directory",
            "isBranch": true,
            "size": 0
        },
        {
            "directory": "@@@:/",
            "name": "backups/",
            "id": "@@@:/bin/",
            "type": "directory",
            "isBranch": true,
            "size": 0
        },
        {
            "directory": "@@@:/",
            "name": "backups/",
            "id": "@@@:/boot/",
            "type": "directory",
            "isBranch": true,
            "size": 0
        },
        {
            "directory": "@@@:/",
            "name": ".autofsck",
            "id": "@@@:/.autofsck",
            "type": "file",
            "isBranch": false,
            "size": 290.109375
        }
    ]
}

```
