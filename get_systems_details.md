# (GET)/systems/details

## Description

Gets detailed information for the specified system.  If no system is specified on the URL, gets details for the local system.  At this time, only the local system is supported, so no _sid_ is required.

## Request

### Syntax

```
GET /api/systems/details/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

None.

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
name | system name | string | always
asset | system asset tag | string | always
version | system version | string | always
os_version | system os version | string | always
processors | number of processors | long | always
memory | memory size | string | always
max_backup | max backup size | string | always, may be "not set"

## Example

### Sample Request

```
GET /api/systems/details
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

```
{
    "appliance": [
        {
            "name": "UEB-CentOS6-lmc",
            "asset_tag": "00042-03425-aced4-03524",
            "version": "8.1.0-0.2014061923",
            "os_version": "RecoveryOS release 6.5 (Final)",
            "processors": 2,
            "memory": "3.6 GB",
            "max_backup": "4 TB"
        }
    ],
    "timestamp": 1405447361
}



```