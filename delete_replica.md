# (DELETE)/replicas/{id}

## Description

Delete the replica on the specified system with the specified id.

## Request

### Syntax

```
DELETE /api/replicas/{id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
id | The ID of the replica we want to delete | long | required
sid | The system ID on which the replica is located | long | required
deleteFromHypervisor | flag which indicates if the replica should be deleted from the hypervisor | 0 or 1 | required

### Response

Status code, Status string

#### Parameters


### Examples

#### Sample Request

```
DELETE /api/replicas/12/?sid=3
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
  "deleteFromHypervisor": 1
}

```

#### Sample Response

```
200 Success
```