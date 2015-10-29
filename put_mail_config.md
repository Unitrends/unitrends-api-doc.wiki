# (PUT)/mail-config/?sid={sid}

## Description

Updates the mail configuration for the properties which are passed as input.  These properties are described in the _Parameters_ section.

## Request

### Syntax

```
PUT /api/mail-config/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The input parameters are the same as those returned from the [GET /mail-config](get_mail_config) request.  The parameters are optional, so only those passed in are changed.

Index | Value | Type | Required
--- | --- | --- | ---
smtp | smtp server name or ip address | string | optional
authinfo | indicates if authentication is allowed for the smtp server or not | boolean | optional
bp | mailing list for system (Unitrend BP, backup professional) reports | string | optional
user | username for smtp server for authentication | string | required if authinfo is true
failure | failure report email recipients | string | optional
schedule | schedule summary email recipients | string | optional
html | reports can be sent in html | boolean | optional
pdf | reports can be mailed as a pdf | boolean | optional
replication | replication report email recipients | string | optional
test_mail | test email address | string | optional


## Response

### Parameters

## Examples

### Sample Request

```
PUT /api/mail-config/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
        "failure": "",
        "schedule": "barney.rubble@gmail.com, fred.flintstone@gmail.com",
        "user": "fred.flintstone@gmail.com"
}

```

### Sample Response

HTTP Status: 200 (OK)

Failed mail configuration changes will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
