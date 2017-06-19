# (POST)/backups/certify

## Description

Sets the certify status for backups.

## Request

### Syntax

```
POST /api/backups/certify
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
cert_status | certification status | long | yes
 - | 0: No Certification |
 - | 1: Error during Certification |
 - | 2: Not Certified |
 - | 3: Successfully certified |
 - | 4: Certified, but with a warning |
 - | -1: clear status |
backup_ids | array of backup ids | array of longs | yes

## Response

### Parameters

## Examples

### Sample Request

```
POST /api/backups/certify
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
    "cert_status" : 0,
    "backup_ids" : [4030]
}
```

### Sample Response

Result Object:
```
{
    "result": [
        {
            "code": "0"
        }
    ]
}
```