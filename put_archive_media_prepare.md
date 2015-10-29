# (PUT)/archive/media/prepare/{media}

## Description

Prepares the media by name.  Depending on the type of media, this will involve creation of logical volumes or filesystems on which the archives will be written.

When external storage is added for archiving, a filesystem will be created unless a _metadata_ file is found.  This file is created when attaching an external archive the first time, so that re-attaching will not remove any data.  If no _metadata_ file is found, the system assumes this external archive storage has never been used and it will remove all existing archive sets from the media.

For tapes, this API will rewind the tape and write a tape label, effectively erasing all contents of the tape and preparing for use.

## Request

### Syntax

```
PUT /api/archive/media/prepare/{media-name}/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The name of the media must be specified as part of the URL, as well as the "sid" for the system id on which the media is to be mounted or unmounted.

The user must also specify in an object passed in the folowing fields:

Index | Value | Type | Required
--- | --- | --- | ---
label | label for the media | string | optional
- | up to 12  uppercase, lowercase, digits and underscore characters |
slots |  slots to prepare if a tape changer | string | optional
mount | mount the media after preparation | boolean | optional

## Response

### Parameters

## Examples

### Sample Request

```
PUT /api/archive/media/prepare/USB/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

data passed in:

{
   "label": "FirsteSATA",
}
```


### Sample Response


HTTP Status: 200 (OK)

Failure to prepare the media will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
