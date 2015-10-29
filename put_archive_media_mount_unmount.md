# (PUT)/archive/media/mount/{media} _or_
# (PUT)/archive/media/unmount/{media}

## Description

Mounts or unmounts the specified media by name.

## Request

### Syntax

```
PUT /api/archive/media/mount/{media-name}/?sid=2
PUT /api/archive/media/unmount/{media-name}/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The name of the media must be specified as part of the URL, as well as the "sid" for the system id on which the media is to be mounted or unmounted.

## Response

### Parameters

## Examples

### Sample Request

```
PUT /api/archive/media/unmount/USB/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```


### Sample Response


HTTP Status: 200 (OK)

Failure to mount or unmount the media will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
