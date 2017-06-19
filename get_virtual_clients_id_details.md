# (GET)/virtual_clients/{id}/details

## Description

Gets the information of WIR virtual client or of specified IR session for VMware or Hyper-V.

## Request

### Syntax

```
GET /api/virtual_clients/{id}/details/?type={type}&sid=1
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Required parameters include:

Parameter | Description | Example
---- | ---- | ----
type={type} | type of virtual client either, "wir" or "vm_ir" or "hv_ir" | GET /api/virtual_clients/3/details/?type=wir

Optional filters include:

Filter | Description | Example
---- | ---- | ----
?sid={sid} | return only the virtual client on system id {sid} | GET /api/virtual_clients/3/details/?type=wir&sid=1

## Response

200 success

### Parameters

The information about WIR virtual client includes:

Index | Value | Type | Returned
--- | --- | --- | ---
virtual_client | virtual client information | array | if type=wir

Virtual client information includes:

Index | Value | Type | Returned
--- | --- | --- | ---
virtual_id | id of the virtual client appended with '.wir' | srting | always
vm_name | name of the virtual client | string | always
processors | processors information | long | always
memory | memory information | long | always
included_volumes | included volumes information | array of strings | always
excluded_volumes | excluded volumes information | array of strings | if configured

The information about VMware or Hyper-V instant recovery sessions includes:

Index | Value | Type | Returned
--- | --- | --- | ---
virtual_id | virtual id for the session appended with '.vm_ir' or '.hv_ir | string | if type=vm_ir or hv_ir
type | type of session, either "hv_ir", or "vm_ir" | string | always
vm_name | name of VM | string | always
server_name | name of host if vm_ir or client if hv_ir | string | always
mode | mode of the VM | string | always
- | "audit" |
- | "live" |
- | "restore" |
status | status of the VM | string | always 
created | date created, formatted as a string | string | always
duration | time this VM has existed, formatted as a string | string | always
hypervisor_type | type of hypervisor the virtual client is hosted on | string | if wir
ip_address | IP address of the created virtual client | string | if exists in case of wir


## Example

### Sample Request

```
GET /api/virtual_clients/3/details/?type=wir&sid=2
GET /api/virtual_clients/3.wir/details/?type=wir&sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

```
{
    "virtual_client": [
            {
               "virtual_id": "11.wir",
               "vm_name": "Unitrends_BoltVTA",
               "processors": 1,
               "memory": 4162,
               "included_volumes": [
                     "C:\/",
                     "UnmountedVol:\/{26d7b8c2-2707-11e4-93e8-806e6f6e6963}\/"
                ]
            }
    ],
    "timestamp": 1416919956
}



```