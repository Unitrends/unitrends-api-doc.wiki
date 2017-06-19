# (GET)/replicas/supported

## Description

Given an appliance, returns a description of its Replica features supported.

## Request

### Syntax

```
GET /api/replicas/supported/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
&sid=<sid> | return support array for specified system id only | GET /api/replicas/supported/?sid=1

## Response

200 success

### Parameters

Returns an array of strings, _supported_, which includes the replica types available on this system.  This includes:

* VMware host

only for now

## Examples

### Sample Request

```
GET /api/replicas/supported/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```


{
    "system_id": 1,
    "system_name": "CentOS6-lmc",
    "supported": [
        "VMware host"
     ]
}

```