# (POST)/drtest/send

## Description

Sends a request to initiate a DR test to Unitrends CloudOps.

## Request

### Syntax

```
POST /api/drtest/send
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The body of the request contains the request object, which is formatted and mailed to Unitrends CloudOps.

Name | Description | Type | Required
--- | --- | --- | ---
name | Name of user requesting DR test | string | true
company | Company of user requesting DR test  | string | true
email | Email of user requesting DR test | string | true
phone | Phone number of user requesting DR test | string | true

## Response

### Parameters

## Examples

### Sample Request

```
POST /api/drtest/send
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
        "name": "Fred Flintstone",
        "company: "Acme",
        "email": "fred@acme.com",
        "phone": "1234567890"
}

```

### Sample Response

```
HTTP 201 (Created) on success

```

Failure to send the request will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
