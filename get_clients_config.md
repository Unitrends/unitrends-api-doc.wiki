# (GET)/clients/config

## Description

Get the hardware configuration of the specified client on the specified system.  If a backup ID argument is used, the client information is pulled from the backup itself..  In these cases, we can use the backup to retrieve the client configuration rather than having to contact the client itself.  If a client ID argument is used, the configuration is retrieved from the client, which is a longer operation.

## Request

### Syntax

```
GET /api/clients/config/?sid={sid}&bid={bid}&cid={cid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
&sid={sid} | return configuration of client for specified system id only | GET /api/clients/config/?sid=1&cid=14
&cid={cid} | return configuration of client based on _cid_, the client ID | GET /api/clients/config/?sid=1&cid=14
&bid={bid} | return configuration of client based on _bid_, the backup ID | GET /api/clients/config/?sid=1&bid=384

Either one of _cid_ or _bid_ must be specified to return the client configuration.

### Response

200 success

#### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
name | client name | string | always
id | client ID | long | always
processors | number of processors on the server | long | always
memory | amount of memory on the server in MB | long | always
efi | indicates if EFI boot is supported | string | always
- | "Yes" - EFI BIOS |
- | "No" - PC BIOS |
- | "Unknown" |
disks | indexed array of disks, with the ordering on the client and size in GB | array of longs | always
boot_disk | disk number of the boot disk (starting at 0) | long | always
volumes | array of volume information | array of info | always

The Volume information is specified as:

Index | Value | Type | Returned
--- | --- | --- | ---
label | value name | string | always
critical | indicates if volume is required to boot | Boolean | always
bpdir | indicates if agent is on the volume | Boolean | always
sstate | indicates if system state is on the volume | Boolean | always
exch | indicates if Exchange requires the volume | Boolean | always
sql| indicates if SQL Server requires the volume | Boolean | always


### Examples

#### Sample Request

```
GET /api/clients/config/?sid=1&bid&cid=4
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```

{
     "processors": 1,
     "memory": 1023,
     "disks": [
           40
     ],
     "volume: {
           "label": "C:\",
           "critical": true,
           "bpdir": true,
           "sstate": true,
           "exch": false,
           "sql": false
     }
}

```
