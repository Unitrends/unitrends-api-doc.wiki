# (PUT)/replicas/max_recovery_points

## Description

Modifies the maximum length of a snapshot chain that can be configured by a user, for the specified hypervisor type. Acceptable input is restricted by the actual number of snapshots the hypervisor allows for a virtual machine.  One must always be reserved for the guard, so at most this can be one less than the hypervisor maximum.   

## Request

### Syntax

```
PUT /api/replicas/max_recovery_points/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

recovery_points array includes

Name | Description | Type | Required
--- | --- | --- | ---
hypervisor_type | type of hypervisor | string | always
max_recovery_points | maximum number of recovery points for that hypervisor type | long | always

## Response

201 - Created

## Examples

### Sample Request

```
PUT /api/replicas/max_recovery_points/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324


{
    "recovery_points": [
      {
         "hypervisor_type": "VMware host",
         "max_recovery_points": 31
      }
    ]
}

```