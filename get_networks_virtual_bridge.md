# (GET)/networks/virtual_bridge

## Description

Get the network parameters of the virtual bridge network.  This network is used by Windows Instant Recovery for keeping failover VMs up-to-date as new Windows backups land on the appliance.

## Request

### Syntax

```
GET /api/networks/virtual_bridge/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
/{id}| return only the virtual bridge network specified by id | GET /api/networks/virtual_bridge/?sid=1

### Response

200 success

#### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
network | IP address of the network | string | always
netmask | netmask of the bridge network | string | always
gateway | gateway of the bridge network | string | always
dhcp_range | range of dhcp addresses available for VMs on the virtual bridge network | string | always
message | message to display, e.g., when the bridge is not supported | string | always, may be ""

### Examples

#### Sample Request

```
GET /api/networks/virtual_bridge/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```

{
    "bridge": [
        {
             "network": "192.168.53.0",
             "netmask": "255.255.255.0",
             "gateway": "192.168.53.1",
             "dhcprange": "192.168.53.2,192.168.53.254",
             "message": ""
        }
    ]
}

```
