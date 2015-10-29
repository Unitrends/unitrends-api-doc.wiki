# (PUT)/storage/chap

## Description

Enable/Disable CHAP, including username and password.

## Request

### Syntax

```
PUT api/storage/chap/&sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Type | Required
--- | --- | ---
username | name of CHAP user or NULL to disable CHAP | yes
password | CHAP password | yes, when enabling CHAP, no when disabling CHAP


## Response

### Parameters

## Examples

### Sample Request

```
PUT api/storage/chap/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
        "username": "CHAP_user",
        "password": "new_password"
}

```

### Sample Response

```
HTTP 200 (OK) on success

HTTP 500, internal error, example:

{
  "result": [
      {
        "code": 2,
        "message": "Error setting CHAP user.",
        "link": "http://kb.unitrends.com/33"
      }
  ]
}
```