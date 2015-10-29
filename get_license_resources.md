# (GET)/license/resources

## Description

Get the number of used and licensed resources for the specified system.

## Request

### Syntax

```
GET /api/license/resources/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

### Response

200 success

#### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
resources | limits and usage | array | always
sid | system id | long | always
sname | system name | string | always


The resources has two sub-arrays for _limits_ and _usage_ of license resources.  The fields are defined as follows:

Index | Value | Type | Returned
--- | --- | --- | ---
vms | the limit or usage of VMs | string | always
workstations | the limit or usage of workstations | string | always
servers | the limit or usage of servers | string | always
sockets | the limit or usage of sockets | string | always
applications the limit or usage of applications| string | always


### Examples

#### Sample Request

```
GET /api/license/resources/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```

{
    "license": [
        {
            "resources": {
                "limits": {
                    "applications": 3,
                    "servers": 10,
                    "sockets": 25,
                    "vms": -1,
                    "workstations": 5
                },
                "usage": {
                    "applications": 1,
                    "servers": 4,
                    "sockets": 8,
                    "vms": 25,
                    "workstations": 2
                }
            },
            "sid": 1,
            "sname": "CentOS6-lmc"
        },
        {
            "resources": {
                "limits": {
                    "applications": 5,
                    "servers": 20,
                    "sockets": -1,
                    "vms": -1,
                    "workstations": -1
                },
                "usage": {
                    "applications": 1,
                    "servers": 0,
                    "sockets": 0,
                    "vms": 5,
                    "workstations": 1
                }
            },
            "sid": 3,
            "sname": "UEB-2"
        }
    ]
}


```
