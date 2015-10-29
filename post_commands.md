# (POST)/commands

## Description

Runs the specified, predefined, command on the system specified by the sid.

## Request

### Syntax

```
POST /api/commands/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The body of the request contains the commands object:

Name | Description | Type | Required
--- | --- | --- | ---
name | name of command to run | string | true


## Response

An object with command output is returned with a single "output" string value.

### Parameters

## Examples

### Sample Request

```
POST /api/commands/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
        "name": "Support Tunnel"
}

```

### Sample Response

```
HTTP 201 (Created) with return object:

{
        "output": "Creating support tunnel: 10552\nPlease wait......\n\nYou have successfully connected"
}

```

Failure to run a command will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
