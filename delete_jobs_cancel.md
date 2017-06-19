# (DELETE)/jobs/{ids}/?sid={sid}

## Description

Cancel jobs by one or more job id on the specified system.  Multiple ids must be separated by commas.  If the job is an _ir_ job (instant recovery), the delete API will end the instant recovery session.  If the job is an _flr_ job (file-level recovery), the API will remove the share exposed to the user for file-level recovery.

## Request

### Syntax

```
DELETE /api/jobs/{ids}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

At least one job id is required.  Multiple job ids must be separated by commas.  The system ID on which the jobs are to be cancelled is required.

Name | Description | Type | Required
--- | --- | --- | ---
remote | redirect the job deletion request to the hot backup copy target | boolean | no


### Response

HTTP OK (200), with result array code of 0.

#### Parameters

[Provide description of all return values here]

### Examples

#### Sample Request

```
DELETE /api/jobs/443,444/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response
```
{
    "result": [
        {
            "code": "0"
        }
    ]
}
```

Failure to cancel the job will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format).