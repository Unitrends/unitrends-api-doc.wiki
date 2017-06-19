# (PUT)/joborders/failover/{id}/{mode}

## Description

Invoke a failover via RDR

## Request

### Syntax

```
PUT /api/joborders/failover/{id}/{mode}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Mode
Required. Specifies whether to do a failover or not.  

Mode name | Description | Example
--- | --- | ---
InstantLab | Does not failover after boot. Leaves new VMs up. | /api/joborders/failover/1/InstantLab
Failover | Does an actual failover after boot | /api/joborders/failover/1/Failover

### Parameters

Index | Value | Type | Required
--- | --- | --- | ---
vm_id | vm id from RDR | long | required
restore_point_ref | backup id or snapshot-MoRef | string | required

### Response

200 success

#### Parameters

[Provide description of all return values here]

### Examples

#### Sample Request

```
PUT /api/joborders/failover/14c/failover
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
    "failovers": [
        {
            "vm_id":152,
            "restore_point_ref":"2014"
        },
        {
            "vm_id":153,
            "restore_point_ref":"2016"
        }
    ]
}


```

### Sample Response

HTTP Status: 200 (OK)