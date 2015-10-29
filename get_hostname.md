# (GET)/hostname

## Description

Get the hostname information for one or more systems.

## Request

### Syntax

```
GET /api/hostname/?sid={sid|
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
name | hostname of the system, maximum of 63 characters | string | always
long_name | fully-qualified hostname | string | always
- | The maximum name may be 255 characters with unlimited '.' qualifiers |
system_name | name of system | string | always
system_id | system id | long | always

## Examples

### Sample Request

```
GET /api/hostname
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

```
{
    "data": [
        {
              "name": "Recovery-823",
              "long_name": "Recovery-823.unitrends.com",
              "system_name": "Recovery-823",
              "system_id": 1
        }
    ]
}

```
