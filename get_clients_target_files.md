# (GET)/clients/target-files/{id}/?sid={sid}

## Description

Get a list of files from the specified client at the specified location on the target from the source.  The user must specify a particular system on which the client is located.

## Related Resources

[(GET)/api/clients/files/{id}](get_client_files)

## Request

### Syntax

```
GET /api/clients/target-files/{id}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Required
--- | --- | :---:
&dir= | directory to start with in retrieving file information | string | optional (not needed to get top/volume level)
&last= | name of last item obtained for this directory | string | optional
&count= | number of entries to be returned | long | always (0 if all files)

## Response


### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
data | array of information about the files | array | always
count | number of entries returned | long | always (0 if all files)
target_name | system name of the target | string | always

data array contains:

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
GET /api/clients/target-files/34/?sid=1&dir=@@@:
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
    "target_name": "Target1"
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
