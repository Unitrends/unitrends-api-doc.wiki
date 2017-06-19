# (POST)/hosts

## Description

Adds an entry to /etc/hosts.

## Request

### Syntax

```
POST /api/hosts/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
ip|  IP address associated with this host| string | always
name| name of the host | string | always
long_name | qualified name of the host, e.g., "host.local" | string | optional
aliases | array of names of aliases for this host | array | optional

## Response

201 Created

## Examples

### Sample Request

```
POST /api/hosts/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```
```
{
        "ip": "192.128.104.199",
        "name": "my-hyper-v-win",
        "long_name": "my-hyper-v-win.local"
}

```

### Sample Response

HTTP Status: 201 (Created)

Failed hosts entry creation will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
