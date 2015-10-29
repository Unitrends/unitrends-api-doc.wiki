# (PUT)/inventory/{id}/disks

## Description

Updates the disks protection settings for the node specified by its id.

## Request

### Syntax

```
PUT /api/inventory/{id}/disks/?sid={id}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Index | Value | Type | Required
--- | --- | --- | ---
instance_id | disk instance id | string | yes
key | identifier key, e.g., "2000" | string | yes
is_excluded | whether or not the disk is to be excluded | boolean | yes

## Response

200 success

### Parameters


## Examples

### Sample Request

```
PUT /api/inventory/4/disks/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```

{
    
}

```