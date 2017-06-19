# (GET)/backups/file-list/?sid={sid}&bid={backup_id}&skip={files to skip}&max={items}

## Description

Get a list of _max_ files and their sizes in KB from the specified backup, starting at the offset _skip_.  The user must specify a particular system on which the backup is located.

If the user does not specify the _skip_ option, the API returns files from the start of the backup.  If the user does not specify the _max_ option, the API returns either the number of files in the backup if less than 5000 files, or 5000 files, with an indicator that "more" files are present.  When more files are available, an entry with the property "more", value of 1, is at the end of the file list.

## Request

### Syntax

```
GET /api/backups/files/?sid=1&bid=1140&skip=5000&max=5000
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | -- | :---:
&bid= | backup ID | int |  required
&skip= | number of files to skip | int| optional (default 0)
&max= | number of entries to be returned | long | optional (default 5000)
 | 0 to get all files |

## Response


### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
size | file size in KB | float | always
name | full path of file name | string | always
more | int '1' if more files are available in the backup | int | if more files are in the backup


## Examples

### Sample Request

```
GET /api/backups/file-list/?sid=1&bid=3&skip=100&max=1000
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```
{
    "files": [
        {
            "name": "C:/###Unitrends###/.Unitrends.SystemState.bkf",
            "size": 235795.70,
            "type": "file"
        },
        {
            "name": "C:/Users/LisaC",
            "size": 0,
            "type": "file"
        },
        {
            "name": "C:/Users/LisaC/.pluto.tv",
            "size": 0,
            "type": "file"
        },
        {
            "more": 1
        }

    ]
}

```
