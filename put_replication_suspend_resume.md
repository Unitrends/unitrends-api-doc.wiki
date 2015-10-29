# (PUT)/replication/suspend/target/{target}
# (PUT)/replication/resume/target/{target}

## Description

Suspends/resumes replication from a source to the specified target or targets.

## Request

### Syntax

```
PUT /api/replication/suspend/target/{target-names}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

At least one target name is required; to suspend to more than one target, they should be in a comma-separated list. _Currently only one target is supported for a replicating source_.

### Response

200 success

#### Parameters

[Provide description of all return values here]

### Examples

#### Sample Request

```
PUT api/replication/suspend/target/CloudVault
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

HTTP Status: 200 (OK)


Failed suspension or resumption will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
