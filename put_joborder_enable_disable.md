# (PUT)/joborders/disable/{id}
# (PUT)/joborders/enable/{id}

## Description

Enable/Disable the specified joborder by id.  For the replication joborder, disabling any replication job will disable replication for the entire source.

## Request

### Syntax

```
PUT /api/joborders/disable/{id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

At least one joborder id must be specified.  If the user wishes to enable or disable multiple jobs at once, the ids must be comma-separated.

### Response

200 success

#### Parameters

[Provide description of all return values here]

### Examples

#### Sample Request

```
PUT /api/joborders/disable/2/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

HTTP Status: 200 (OK)


Failed enabling or disabling of a joborder will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
