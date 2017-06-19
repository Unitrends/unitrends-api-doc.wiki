# (DELETE)/psa/config/{config_id}

## Description

Deletes the PSA configuration corresponding to the 'config_id'

## Request

### Syntax

```
DELETE /api/psa/config/{config_id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

ID of the PSA configuration being deleted needs to be passed in the URL.

## Response

200 OK

## Examples

### Sample Request

```
DELETE /api/psa/config/5/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```


### Sample Response

HTTP Status: 200 (OK)

Result Object:
```
{
  "result": [
    {
      "code": "0"
    }
  ]
}

```
