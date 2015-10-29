# (POST)/feedback

## Description

Sends a feedback message to Unitrends.  No _sid_ parameter is needed for this API.

## Request

### Syntax

```
POST /api/feedback
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The body of the request contains the feedback object, which is formatted and mailed to Unitrends.

Name | Description | Type | Required
--- | --- | --- | ---
name | name of user providing feedback | string | true
email | email address of user providing feedback | string | true
version | system version for which user is providing feedback | string | true
message| feedback text message | string | true

## Response

### Parameters

## Examples

### Sample Request

```
POST /api/feedback
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
        "name": "Fred Flintstone",
        "email": "fred@acme.com",
        "version": "9.0.1",
        "message":  "Please clarify the error message seen when a backup fails."
}

```

### Sample Response

```
HTTP 201 (Created) on success

```

Failure to send feedback will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
