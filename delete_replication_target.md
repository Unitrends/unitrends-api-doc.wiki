# (DELETE)/replication/target

## Description

Remove the replication target as specified by target name.  If more than one target is to be removed, the names must be in a comma-separated list.

## Request

### Syntax

```
DELETE /api/replication/target/{targets}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Required
--- | --- | ---
target | The hostname(s) of the target system to which we want to stop replication | always

### Response

Status code, Status string

#### Parameters


### Examples

#### Sample Request

```
DELETE /api/replication/target/target1,myalternatetarget
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

```
200 Success
```

Failed target removal will return HTTP Status 500 with a result object with an error message and KB link.
