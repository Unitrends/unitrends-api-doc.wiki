# (PUT)/joborders/run/{id}

## Description

For joborders with schedules, run it now.  Replication jobs have no schedule so a "Run" operation does not apply.  This allows user so re-run failed jobs easily by selecting the job and then re-running it.

## Request

### Syntax

```
PUT /api/joborders/run/{id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

At least one joborder id must be specified.  If the user wishes to run multiple jobs at once, the ids must be comma-separated.

### Response

200 success

#### Parameters

[Provide description of all return values here]

### Examples

#### Sample Request

```
PUT /api/joborders/run/14/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

HTTP Status: 200 (OK)


Failed starting of a joborder will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
