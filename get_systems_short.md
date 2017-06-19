# (GET)/systems/short

## Description

Gets a list of systems ids and names.
## Request

### Syntax

```
GET /api/systems/short/
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

None.

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
id | system id | string | always
name | system name | string | always

## Example

### Sample Request

```
GET /api/systems/short
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

```
{
  "system_list": [
    {
      "id": 1,
      "name": "Sonja202"
    },
    {
      "id": 34,
      "name": "Sonja207"
    }
  ],
  "timestamp": 1490049502
}



```