# (PUT)/replication/restart

## Description

Restarts the replication processes on the specified system.  This API is used typically if there have been problems in the connection between the source and target and the operation restarted.  Restart typically happens automatically but this API is provided for a forced restarted in cases where absolutely required.

## Request

### Syntax

```
PUT /api/replication/restart/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

/?sid={sid}, system on which the replication processes are to be restarted.

### Response

200 success

#### Parameters

[Provide description of all return values here]

### Examples

#### Sample Request

```
PUT /api/replication/restart/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

HTTP Status: 200 (OK)


Failed restart will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
