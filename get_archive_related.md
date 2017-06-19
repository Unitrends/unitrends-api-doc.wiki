# (GET)/archive/related/{id}

## Description

Given an archive id, and an instance number, return the list of archive IDs that would need to be imported to the appliance to get a restorable group of backups.  For example, given an incremental archive, the group would contain the current incremental and any prior incrementals, to the full on which these incrementals are based.  If a full backup is specified, the related archives will be just the ID of the archive specified as input.

### Request

### Syntax

```
GET /api/archive/related/{id}/?sid={sid}&instance={instance_id}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
&instance | on URL, the instance ID for which we want to return the related backups | long | required
&sid | on URL, the system on which the archives are to be restored | long | required

## Response

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
ids | ordered comma-separated list of archive ids to be restored | string | always

## Examples

### Sample Request

```
GET /api/archive/related/85/?sid=1&instance=30
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```
{
    "ids": "5, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85",
    "timestamp": 1430354869
}

```