# (PUT)/settings/?sid={sid}

## Description

Updates one or more settings for a specified section in the master.ini settings file.  The modification will take place on the system specified by the sid, or the local system if no sid is provided.

**Warning:  this is an advanced API.  Do not modify settings unless you are clear on exactly why a value should be modified.**

## Request

### Syntax

```
PUT /api/settings/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
section | section name in which fields are to be updated | string | required
field | Field to be updated | string | either this or data array
value  | New value | string or int | either this or data array
data | array of fields and values to be updated | array | either this or individual field and value

The field names are those returned from [(GET)/settings](get_settings).

## Response

### Parameters

## Examples

### Sample Request

```
PUT /api/settings/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

data passed in:

```
{
        "section":      "Replication",
        "field":        "RetryCount",
        "value":        3

}
```

or to modify multiple fields:

```

{
        "section": "Replication",
        "data": [
        {
                "field":        "RetryCount",
                "value":        4
        },
        {
                "field":        "ReportTime",
                "value":        "10:02"
        }
        ]
}

```

### Sample Response

HTTP Status: 200 (OK)

Failed settings updates will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
