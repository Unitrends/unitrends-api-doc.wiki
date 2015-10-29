# (PUT)/credentials/bind/instance/{instance-id}

## Description

Binds the specified credential to the specified instance on the selected system.

## Request

### Syntax

```
PUT /api/credentials/bind/instance/{credential-id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The body of the request contains the credentials object.

Name | Description | Type | Required
--- | --- | --- | ---
instance_ids | comma separated list of instance ids | string | true
app_aware | indicates if instance will use app-aware processing | boolean | true

## Response

### Parameters

## Examples

### Sample Request

```
PUT /api/credentials/bind/instance/10/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
      "instance_ids": "4,5",
      "app_aware": true
}

```

### Sample Response

```
HTTP 200 (OK) on success

```

Failure to bind  the credentials will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)