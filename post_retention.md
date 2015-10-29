# (POST)/retention

## Description

Applies GFS retention policies to protected assets

## Request

### Syntax

```
POST /api/retention
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
retention | retention settings array | array | always
sid | system ID | int | optional
 
Retention array includes:

Name | Description | Type | Required
--- | --- | --- | ---
instance_id | instance ID | int | always
policy_id | policy ID | int | always

## Response

201 Created

## Examples

### Sample Request

```
POST /api/retention
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```
```
{
   "retention":[
        {
            "instance_id":40,
            "policy_id":3
        },
        {
            "instance_id":39,    
            "policy_id":1
        }
    ]
}
```

### Sample Response

HTTP Status: 201 (Created)

Failed policy creation will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
