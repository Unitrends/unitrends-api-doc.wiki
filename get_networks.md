# (GET)/networks

## Description

Get the network information for the specified system.

## Request

### Syntax

```
GET /api/networks/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
/{id}| return only the network specified by id | GET /api/networks/eth0

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
id | network id | TBD (int?  string ?) | always
name | network name | string | always
ip | IP address | string | always
netmask | IP address | string | always
gateway | Gateway address | string | always
mac_address | MAC address | string | always
network_type | "static" or "DNS" | string | always
"boot" | indicates if network is started on boot | boolean | always
"link" | indicates if link is active | boolean | always
"speed" | Link speed, e.g., "1Gb/sec", "10 GB/sec" | string | always
"duplex" | "full" or "half" | string | always
"dns1" | Primary DNS address or null if not defined | string | always
"dns2" | Secondary DNS address or null if not defined | string | always
"search" | DNS domain search address strings | comma separated strings | always
"dns" | All DNS addresses | array of strings | always

## Examples

### Sample Request

```
GET /api/networks/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```

{
    "networks": [
        {
            "id": "eth0",
            "name": "eth0",
            "dns": [
                "192.168.20.168",
                "192.168.20.100",
                "192.168.20.19"
            ],
            "dns1": "192.168.20.168",
            "dns2": "192.168.20.100",
            "search": "unitrends.com, google.com",
            "ip": "10.101.208.186",
            "netmask": "255.255.255.0",
            "gateway": "10.101.208.1",
            "mac_address": "00:50:56:A2:C2:35",
            "network_type": "static",
            "boot": true,
            "link": true,
            "speed": "1 Gb/s",
            "duplex": "full"
        },
        {
            "id": "eth1",
            "name": "eth1",
            "dns": [
                "192.168.20.168",
                "192.168.20.100"
            ],
            "dns1": "192.168.20.168",
            "dns2": "192.168.20.100",
            "search": "unitrends.com",
            "ip": "10.101.208.187",
            "netmask": "255.255.255.0",
            "gateway": "10.101.208.1",
            "mac_address": "00:50:56:A2:C3:40",
            "network_type": "static",
            "boot": true,
            "link": true,
            "speed": "10 Gb/s",
            "duplex": "full"
      }
  ]
}

```
