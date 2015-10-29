# (PUT)/replication/suspend/source
# (PUT)/replication/resume/source

## Description

Suspends/resumes replication on a source system based on its hostname.

## Request

### Syntax

```
PUT /api/replication/suspend/source/?sid={sid}
PUT /api/replication/resume/source/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

One source system id (sid) is required.  This API allows for a target to suspend replication from selected sources while other sources continue to replicate.

### Response

200 success

#### Parameters

&sid={sid} - id of the system for which we are suspending (the target).

Index | Value | Type | Required
--- | --- | --- | ---
source_hostname | hostname of the source that should be suspended | string | yes


### Examples

#### Sample Request

```
PUT /api/replication/suspend/source/?sid=2,4,7
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

HTTP Status: 200 (OK)


Failed suspension or resumption of replication will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
