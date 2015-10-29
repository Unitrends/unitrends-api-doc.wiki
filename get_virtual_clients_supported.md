# (GET)/virtual_clients/supported

## Description

Given an appliance, returns a description of its WIR features supported.

## Request

### Syntax

```
GET /api/virtual_clients/supported/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
&sid=<sid> | return support array for specified system id only | GET /api/virtual_clients/supported/?sid=1

## Response

200 success

### Parameters

Returns an array of strings, _supported_, which includes the WIR types available on this system.  These modes are:

* Unitrends appliance
* VMware host
* Hyper-V host

## Examples

### Sample Request

```
GET /api/virtual_clients/supported/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```


{
    "wir": [
        {
            "system_id": 1,
            "system_name": "CentOS6-lmc",
            "supported": [
                "VMware host",
                "Hyper-V host"
            ]
        },
        {
            "system_id": 2,
            "system_name": "Recovery-833",
            "supported": [
                "VMware host",
                "Hyper-V host",
                "Unitrends appliance"
            ]
        }
    ]
}

```
