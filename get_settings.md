# (GET)/settings

## Description

Get master.ini settings configuration information.

## Request

### Syntax

```
GET /api/settings/?sid={sid}
GET /api/settings/{section name}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The user may optionally specify a section name.  If none is defined, the settings for all sections in the master.ini will be returned.  If a section name has a space in it, e.g., "Server Information", use a caret (^) when adding the section name to the URL.

### Response

200 success

#### Parameters

Name | Description | Type | Returned
--- | --- | --- | ---
field | name of the field in this section | string | always
description | more detailed description of the field | string | always, may be ""
value | value of the field in this section | string | always

### Examples

#### Sample Request

```
GET /api/settings/Server^Information/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response
```
{
    "Server Information": [
        {
            "description": "",
            "field": "Server1",
            "value": "Enterprise-UEB"
        },
        {
            "description": "",
            "field": "Version",
            "value": "9.0.0"
        }
    ],
    "timestamp": 1456273541
}


```