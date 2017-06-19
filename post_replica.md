# (POST)/replicas

## Description

Creates a replica based on the input parameters.

## Request

### Syntax

```
POST /api/replicas/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
replica | information of the replica being created | array | required

replica_info array includes:

Name | Description | Type | Required
--- | --- | --- | ---
instance_id | instance id | long | required
replica_name | name of replica VM being created | string | required
number_of _recovery_points | number of recovery points to be retained | long | required
hypervisor_info | the hypervisor information | array | required

hypervisor_info array includes:

Name | Description | Type | Required
--- | --- | --- | ---
vm_location | datastore or path where VM would be created | string | required
esx_host | ESX UUID of the ESX server | string | required
pool | resource key pool | string | optional

## Response

201 - Created
Replica ID, job ID of the create operation and job ID of the first restore are returned

### Parameters

## Examples

### Sample Request

```
POST /api/replicas/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
   "replica":{
  	 "instance_id":5,
  	 "replica_name":"BoltVTA_replica",
  	 "number_of_recovery_points":1,
  	 "hypervisor_info":{
  		"vm_location":"datastore3 (2)",
  		"esx_host":"49434d53-0200-909a-2500-9a902500e3ce"
		}
	}
}
```

### Sample Response

Successfully created a new replica VM, and its id is 26.

HTTP Status: 201 (Created)

Result Object:
```
{
   "result": [
       {
           "replica_id": 26,
           "create_job_id": 124,
           "restore_job_id": 125
       }
   ]
}

```