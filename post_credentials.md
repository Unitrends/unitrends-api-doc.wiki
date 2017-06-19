# (POST)/credentials

## Description

Creates a new credentials entry, that can subsequently be associated with a client, an application, or an instance.

## Request

### Syntax

```
POST /api/credentials/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The body of the request contains the credentials object:

Name | Description | Type | Required
--- | --- | --- | ---
username | credential username | string | true
password | credential password| string | true
is_default | use this as the default password or not | boolean | true
display_name | the display name for this credential | string | false
domain | domain for this credential | string | false
target_name | special type of credentials defined for the source to perform self-service target operations. The supplied target's name must have completed the Hot Copy Backups configuration process. No other values are permitted as the system defines the content to match the target's portal user. | string | false

## Response

### Parameters

## Examples

### Sample Request

```
POST /api/credentials/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
      "display_name": "My-New-Credential",
      "username": "root",
      "password": "help-me",
      "domain": "my-world.com",
      "is_default": false
}

```

### Sample Response

```
HTTP 201 (Created) on success

```

Failure to create the credentials will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
