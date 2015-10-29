# (GET)/mail-config

## Description

Returns the mail configuration information about the specified system.

## Request

### Syntax

```
GET /api/mail-config/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
smtp | smtp server name or ip address | string | only if set
authinfo | indicates if authentication is allowed for the smtp server or not | boolean | always
bp | mailing list for system (Unitrend BP, backup professional) reports | string | always, may be ""
user | username for smtp server for authentication | string | only if authinfo is true
failure | failure report email recipients | string | always, may be ""
schedule | schedule summary email recipients | string | always, may be ""
html | reports can be sent in html | boolean | always
pdf | reports can be mailed as a pdf | boolean | always
replication | replication report email recipients | string | always, may be "" (1)


(1) not available in release 9.0.

## Examples

### Sample Request

```
GET /api/mail-config/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```

{
    "data": {
        "authinfo": true,
        "failure": "",
        "html": false,
        "pdf": true,
        "schedule": "barney.rubble@gmail.com",
        "smtp": "smtp.gmail.com",
        "bp": "",
        "user": "fred.flintstone@gmail.com"
    }
}


```
