# (GET)/networks/ir

## Description

Get the networks associated with an ir vm

## Request

### Syntax

```
GET /api/networks/ir/?sid={sid}&hypervisor_type={hypervisor-type}&iid={instance-id}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Required parameters include:

Filter | Description | Example
---- | ---- | ----
hypervisor_type | hypervisor host-type | GET /api/networks/ir/?sid=1&hypervisor_type=VMware&iid=47
- | VMware or Hyper-V | GET /api/networks/ir/?sid=1&hypervisor_type=Hyper-V&iid=35
iid | instance id | GET /api/networks/ir/?sid=1&hypervisor_type=VMware&iid=34


Optional filters include:

Filter | Description | Example
---- | ---- | ----
sid | on URL, get networks for given system | GET /api/networks/ir/?sid=2&hypervisor_type=VMWare&iid=17

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
network_adapter |  | string | always
network_connection |  | string | always
network_connection_moref |  | string | always

## Examples

### Sample Request

```
GET /api/networks/ir/?sid=1&hypervisor_type=VMware&iid=47
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```

{
    "networks": [
        {
            "network_adapter": "Network adapter 1",
            "network_connection": "VM Network 2",
            "network_connection_moref": "network-146"
        }
    ],
    "timestamp": 1462220942
}


```
