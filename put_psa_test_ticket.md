# (PUT)/psa/test_ticket/{config_id}

## Description

Sends a test ticket related to the 'config_id' mentioned in the URL

## Request

### Syntax

```
PUT /api/psa/test_ticket/{config_id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

ID of the PSA configuration for which the test ticket is being sent needs to be passed in the URL.

## Response

200 OK or 500 Internal Server Error when ticket creation fails along with an error message

## Examples

### Sample Request

```
PUT /api/psa/test_ticket/5/?sid=1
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
