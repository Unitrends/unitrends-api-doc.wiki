# (GET)/updates/status

## Description

Get the status of system updates.

While updates are running, the _version_status_ field in [(GET)/systems](get_systems) will return the status as _update_in_progress_.

## Request

### Syntax

```
GET /api/updates/status/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

### Response

200 success

#### Parameters

### Examples

#### Sample Request

```
GET /api/updates/status/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```

{
   "updates": [
        "sid": 1,
        "sname": "CentOS6-lmc",
        "status_string": "Updates in progress, 3 packages remaining.",
        "remaining": 3
    ]
}

```

Update failures will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format), as in:

```
{
   "result": [
       {
           "code": 1345,
           "message":  "Update failed on package 'uxi'.  Please retry.",
           "link": "http://kb.unitrends.com/213"
       }
   ]
}

```

