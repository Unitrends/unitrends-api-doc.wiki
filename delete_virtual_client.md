# (DELETE)/virtual_clients/{id}

## Description

Delete the virtual client on the specified system with the specified id.

## Request

### Syntax

```
DELETE /api/virtual_clients/{id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
id | The ID of the virtual client we want to delete | long | Yes
sid | The system ID on which the virtual client is located | long | Yes
type | "wir" or "hv_ir" or "vm_ir" | string | Yes
deleteFromHypervisor | flag which indicates if the VM should be deleted from the hypervisor | 0 or 1 | Yes, if type=wir

### Response

Status code, Status string

#### Parameters


### Examples

#### Sample Request

```
DELETE /api/virtual_clients/12/?sid=3
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
  "type": "wir",
  "deleteFromHypervisor": 1
}

```

#### Sample Response

```
200 Success
```
