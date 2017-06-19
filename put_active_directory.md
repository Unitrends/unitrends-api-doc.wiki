# (PUT)/active-directory/?sid={sid}

## Description

Updates one or more active directory configuration fields on the system specified by the sid, or the local system if no sid is provided.

## Request

### Syntax

```
PUT /api/active-directory/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
field | Field to be updated | string | required
value  | New value | string | required

The field names are those returned from [(GET)/active-directory](get_active_directory).

## Response

### Parameters

## Examples

### Sample Request

```
PUT /api/active-directory/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

data passed in:

```
{
    "field": "AD_AuthenticationEnabled",
    "value": "No"
}
```

or to modify multiple fields:

```
[
        {
                "field": "AD_AuthenticationEnabled",
                "value": "Yes"
        },
        {
                "field": "AD_UseSSL",
                "value": "Yes"
        },
        {
                "field": "AD_ServerName",
                "value": "fred"
        },
        {
                "field": "AD_DomainName",
                "value": "unitrends.com"
        }
]

```

### Sample Response

HTTP Status: 200 (OK)

Failed Active-directory configuration update will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
