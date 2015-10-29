# (DELETE)/archive/catalog/{id}

## Description

Delete the archive set denoted by _id_ from the system's archive catalog/database.  This includes the record of the archive set, the archives in the set, and the filenames.  If the archive set is from a currently-active archive job, this call will fail.

To get the catalog data base, the user will need to re-created it using [(POST)/archive/catalog](post_archive_catalog).

## Request

### Syntax

```
DELETE /api/archive/catalog/{id}/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Required
--- | --- | ---
id| The id of the joborder we want to delete | Yes

### Response

Status code, Status string

#### Parameters


### Examples

#### Sample Request

```
DELETE /api/archive/catalog/12/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

```
200 Success
```
