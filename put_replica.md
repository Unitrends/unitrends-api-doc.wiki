# (PUT)/replicas/{id}

## Description

Modifies a replica VM based on the input parameters.

## Request

### Syntax

```
POST /api/replicas/{id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
replica | information of the replica VM being modified | array | required

replica_info array includes:

Name | Description | Type | Required
--- | --- | --- | ---
processors | number of processors | long | optional
memory | memory in MB | long | optional
number_of_recovery_points | number of recovery points to be retained | long | optional


## Response

200 - OK

### Parameters

## Examples

### Sample Request

```
PUT /api/replicas/3/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
   "replica":{
  	 "processors":5,
  	 "memory":12288,
  	 "number_of_recovery_points":1
	}
}
```

### Sample Response

Successfully modified the replica VM

HTTP Status: 200 (OK)