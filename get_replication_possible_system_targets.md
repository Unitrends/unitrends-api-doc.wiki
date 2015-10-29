# (GET)/replication/possible-system-targets

## Description

Runs on a source, returns the list of possible replication targets that are managed by the local appliance.  Similar to GET /api/systems, except that all systems that are returned must meet the criteria to be a valid target, i.e., OpenVPN must be configured, the version of the target must be at or higher than the version of the source, and the candidate system must have a role of replication target.

## Request

### Syntax

```
GET /api/replication/possible-system-targets/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters


### Response

200 success

#### Parameters

#### Parameters

An array of objects, where each item is a system that is a valid possible replication target.

Index | Value | Type | Returned
--- | --- | --- | ---
name | host name of the possible target system for which we are returning targets | string | always
id | id of the possible target system | long | always
version | the release version on the possible target system | string | always
targets | the number of targets that are already replicating to this target | long | always
mb_size | the capacity of the target in MB (** under assessment ** | long | always
mb_free | the amount of free space on the target in MB (** under assessment**) | long | always
targets | array of targets for this system, properties below | array | always, may be empty

### Examples

#### Sample Request

```
GET /api/replication/possible-system-targets/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response
```
{
    "systems": [
        {
            "name": "UEB-2",
            "id": 1,
            "targets": 4,
            "mb_size": 10943,
            "mb_free": 9423,
            "version": "9.0.3"
        }
    ]
}

```