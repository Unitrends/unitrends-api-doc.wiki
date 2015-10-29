# (GET)/networks/hypervisor-switch

## Description

Get the network switch names for a given hypervisor

## Request

### Syntax

```
GET /api/networks/hypervisor-switch/?sid={sid}&hypervisor_type={hypervisor-type}&hypervisor={hypervisor}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Required parameters include:

Filter | Description | Example
---- | ---- | ----
hypervisor_type | hypervisor host-type | GET /api/networks/hypervisor-switch/?sid=1&hypervisor_type=VMware&hypervisor=49434d53-0200-909a-2500-9a902500e3ce
- | VMware or Hyper-V | GET /api/networks/hypervisor-switch/?sid=1&hypervisor_type=Hyper-V&hypervisor=HyperV
hypervisor | ESX UUID for VMware, or client name for Hyper-V | GET /api/networks/hypervisor-switch/?sid=1&hypervisor_type=VMware&hypervisor=49434d53-0200-909a-2500-9a902500e3ce


Optional filters include:

Filter | Description | Example
---- | ---- | ----
sid | on URL, get switches for given system | GET /api/networks/hypervisor-switch/?sid=2&hypervisor_type=VMWare&hypervisor=49434d53-0200-909a-2500-9a902500e3ce

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
names| network switch names | array of comma separated strings | always

## Examples

### Sample Request

```
GET /api/networks/hypervisor-switch/?sid=1&hypervisor_type=VMware&hypervisor=49434d53-0200-909a-2500-9a902500e3ce
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```

{
    "names": [
            "switch-1",
            "vpn-2"
    ]
}

```
