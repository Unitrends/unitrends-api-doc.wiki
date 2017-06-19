# (GET)/hosts

## Description

Get host entries from /etc/hosts.

## Request

### Syntax

```
GET /api/hosts/?sid={sid}
GET /api/hosts/{hostname}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The user may optionally specify a host name.  If none is defined, all hosts are returned.

### Response

200 success

#### Parameters

Name | Description | Type | Returned
--- | --- | --- | ---
name| name of the host | string | always
ip| IP address associated with this host | string | always
local| true if accessing the host entry for this appliance, false otherwise | boolean | always
long_name | qualified name of the host, e.g., "host.local" | string | optional
aliases | array of names of aliases for this host | array | optional

### Examples

#### Sample Request

```
GET /api/hosts/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response
```
{
    "data": [
        {
            "ip": "127.0.0.1",
            "local": false,
            "long_name": "localhost.localdomain",
            "name": "localhost"
        },
        {
            "ip": "192.168.100.201",
            "local": true,
            "long_name": "HVFree.local",
            "name": "HVFree"
        },
        {
            "aliases": [
                "oldLaptop"
            ],
            "ip": "192.168.6.158",
            "local": false,
            "long_name": "long_hostlaptop.test.com",
            "name": "MyLaptop"
        },
        {
            "ip": "192.168.100.160",
            "local": false,
            "name": "UEB-Free"
        }
    ],
    "timestamp": 1456798864
}



```