# (DELETE)/active-direcotry/?sid={sid}

## Description

Delete the active directory configuration data, setting field values back to their original defaults.  If no sid is specified, the configuration from the local system is cleared.

Values that are re-set to their (unconfigured) defaults are the ones returned from  [(GET)/active-directory](get_active_directory).

## Request

### Syntax

```
DELETE /api/active-directory/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optionally, the sid of the system on which we want to delete/clear the parameters (local system is the default).

### Response

Status code, Status string

#### Parameters


### Examples

#### Sample Request

```
DELETE /api/active-directory/?sid=22
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

```
200 Success
```

Failed active-directory configuration deletion will return HTTP Status 500 with a result object with an error message and KB link.
