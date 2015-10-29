# (GET)/assets

## Description

Returns the list of assets given the filters provided.  This is a superset of get clients, returning both the clients and VMs, and applications, with more filter capabilities, to get clients with certain applications, VMs that are also clients (known as client-vms), etc.

## Request

### Syntax

```
GET /api/protected-assets/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | :---:
?sid={sid} | The system ID for the system for which we want to get protected assets | long | No
&grandclient | True to get the list of assets created as a by-product of replication | boolean | No


## Response

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
id | client id | long | always
name | client name | string | always
applications | sub-array of applications

## Examples

### Sample Request

### Sample Response