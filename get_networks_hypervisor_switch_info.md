# (GET)/networks/hypervisor-switch/info

## Description

Get the network switch names and identifiers for a given hypervisor

## Request

### Syntax

```
GET /api/networks/hypervisor-switch/info/?sid={sid}&hypervisor_type={hypervisor-type}&hypervisor={hypervisor}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Required parameters include:

Filter | Description | Example
---- | ---- | ----
hypervisor_type | hypervisor host-type | GET /api/networks/hypervisor-switch/info/?sid=1&hypervisor_type=VMware&hypervisor=49434d53-0200-909a-2500-9a902500e3ce
- | VMware or Hyper-V | GET /api/networks/hypervisor-switch/info/?sid=1&hypervisor_type=Hyper-V&hypervisor=HyperV
hypervisor | ESX UUID for VMware, or client name for Hyper-V | GET /api/networks/hypervisor-switch/info/?sid=1&hypervisor_type=VMware&hypervisor=49434d53-0200-909a-2500-9a902500e3ce


Optional filters include:

Filter | Description | Example
---- | ---- | ----
sid | on URL, get switches for given system | GET /api/networks/hypervisor-switch/info/?sid=2&hypervisor_type=VMWare&hypervisor=49434d53-0200-909a-2500-9a902500e3ce

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
names| network switch names | string | always
network_identifier |  | string | always

## Examples

### Sample Request

```
GET /api/networks/hypervisor-switch/info/?hypervisor=00000000-0000-0000-0000-002590943c84&hypervisor_type=vmware
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```
{
    "switches": [
        {
            "name": "VM Network 2",
            "network_identifier": "HaNetwork-VM Network 2"
        },
        {
            "name": "VM Network",
            "network_identifier": "HaNetwork-VM Network"
        },
        {
            "name": "Internal-172-20-1",
            "network_identifier": "HaNetwork-Internal-172-20-1"
        },
        {
            "name": "Internal-172-21-2",
            "network_identifier": "HaNetwork-Internal-172-21-2"
        },
        {
            "name": "Isolated Network",
            "network_identifier": "HaNetwork-Isolated Network"
        }
    ],
    "timestamp": 1463595512
}

```
