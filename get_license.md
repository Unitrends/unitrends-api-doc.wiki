# (GET)/license

## Description

Get the license information for the specified system or systems.

## Request

### Syntax

```
GET /api/license/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
name | license class (if applicable) or host | string | always
install_date | formatted date of license installation | string | always
expiration_date | formatted expiration date of the license | string | always (none if no expiration)
feature_string | feature string | string | always
feature_string_description | formatted description of license features | string | always
key | license key | string | always
class | license class | string | always
- | UNREG - unregistered |
- | FREE - free |
- | NFR - not for resale |
- | TRIAL - trial  |
- | ENTRB - Enterprise Edition per TB |
- | ENTRR - Enterprise Edition per resource |
- | PHY - Enterprise Edition - Physical system |
mkt_name | licensing "marketing" name | string | if defined


## Examples

### Sample Request

```
GET /api/license/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

```
{
    "expiration_date": "never",
    "feature_string": "ENTRR,MUX=10,VM=50,SOC=100,SRV=50,WRK=50,VC=INF,RC=INF,D2D=INF,ENC,ADX,APP=30",
    "feature_string_description": "Unlimited Replication or Backups, Encryption, Archiving",
    "install_date": "Tue Apr 29 16:56:38 2014",
    "key": "65336cef793dfbe982d39d5ae2a90cf6f59cf164",
    "name": "Enterprise Edition",
    "timestamp": 1415233854,
    "class": "ENTRR",
    "mkt_name": "Enterprise Plus"
}

```
