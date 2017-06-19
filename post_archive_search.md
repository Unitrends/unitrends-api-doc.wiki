# (POST)/archive/search

## Description

Search archives for a file or files in the archive catalog that meet the search criteria.

**Note that searching backups is asynchronous but searching archives is not.**

## Request

### Syntax

```
POST /api/archive/search/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The search object is specified as:

Name | Description | Type | Required
--- | --- | --- | ---
client_name | name for the client's archives we want to search | long | yes
name | filename or pattern | string | yes
expression | regular expression search or not | boolean | no
case | ignore case | boolean | no
start_date | file start date | string | no
end_date | file end date | string | no
start_size | file size minimum, in KB | long | no
end_size | file size maximum, in KB | long | no
include | use search criteria to include or exclude files | boolean | optional (default is true)
max_count | maximum number of results to return | long | optional (default is 1000)

## Response

### Parameters

Name | Description | Type | Returned
--- | --- | --- | ---
id | the archive id of the archive the file was found | long | always
set_id | the archive set id from which the file came | long | always
size | the file size in KB | long | always
date | the file's last modified date | string | always
media_serial | the media serial of the media the archived file is stored on | string | always
archive_date | the date of the original archive (backup copy) | string | always

## Examples

### Sample Request

```
POST /api/archive/search/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
    "name": "master.bak",
    "case": true,
    "client_name": "File-Level-Client"
}
```

### Sample Response

```
{
    "files": [
    {
        "media_serial": "1277b774-44e3-11e4-8c71-000",
        "filename": "C:/etc/Master.bak",
        "size": 0,
        "date": "03\/11\/2015 11:53:50 am",
        "id": 109,
        "set_id": 18,
        "archive_date": "03\/12\/2015 10:12:43 am"
    },
    {
        "media_serial": "1277b774-44e3-11e4-8c71-000",
        "filename": "C:/etc/Master.bak",
        "size": 0,
        "date": "12\/09\/2014 10:29:35 am",
        "id": 108,
        "set_id": 18,
        "archive_date": "02\/10\/2015 12:25:21 pm"
    }
    ],
    "timestamp": 1428964446
}
```