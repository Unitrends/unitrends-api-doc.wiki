# (PUT)/jobs/suspend/{ids}

## Description

Suspend active jobs by one or more job id.  Multiple ids must be separated by commas.

## Request

### Syntax

```
PUT api/jobs/suspend/{id}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

At least one job id is required.  Multiple job ids must be separated by commas.

## Response

200 success

### Parameters

[Provide description of all return values here]

## Examples

### Sample Request

```
PUT api/jobs/suspend/443,444
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response
```
{
    "result": [
        {
            "code": "0"
        }
    ]
}
```

# (PUT)/jobs/resume/{ids}

## Description

Resume suspended jobs by one or more job id.  Multiple ids must be separated by commas.

## Request

### Syntax

```
PUT api/jobs/resume/{id}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

At least one job id is required.  Multiple job ids must be separated by commas.

### Response

200 success

#### Parameters

[Provide description of all return values here]

### Examples

#### Sample Request

```
PUT api/jobs/resume/443,444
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



