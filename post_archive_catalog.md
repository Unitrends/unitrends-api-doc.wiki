# (POST)/archive/catalog/

## Description

Creates new catalog entries by importing from one or more of the archive sets on the media onto the system.  This data includes a record about the set and all archives included in that set, and all files associated with these archives.  The API returns to the user prior to the filenames being imported completely, so the status field when looking at set information using [GET /archive/sets](get_archive_sets) will show the status as "Importing", changing to "Imported" once completed.

## Request

### Syntax

```
POST /api/archive/catalog/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The user must also specify in an object passed in the following fields:

Index | Value | Type | Required
--- | --- | --- | ---
name | name of media from which sets are being imported into the catalog | string | required
slots |  slots to prepare if a tape changer | string | optional
force | if a tape or changer, allow the user to force a scan of a tape | boolean | optional
- | that is previously known to the archiving system |

## Response

### Parameters

## Examples

### Sample Request

```
POST /api/archive/catalog/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

data passed in:

{
   "name": "eSATA",
}
```


### Sample Response


HTTP Status: 201 (Created)

Failure to initiate the creation of the task to import the new catalog information will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
