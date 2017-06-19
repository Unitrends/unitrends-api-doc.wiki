# (DELETE)/sla-policies/{id}

## Description

Delete the SLA Policy with the specified id.

## Request

### Syntax

```
DELETE /api/sla-policies/{id}/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Required
--- | --- | ---
id| The id of the policy we want to delete | Yes
purge_all | true if the policy and associated backup and copy jobs are to be deleted | No
 | default: false, only delete the policy |

### Response

Status code, Status string

#### Parameters


### Examples

#### Sample Request

```
DELETE /api/sla-policies/12/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

```
200 Success
```