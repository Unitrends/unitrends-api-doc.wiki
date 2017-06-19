# (PUT)/virtual_client

## Description

Modifies a virtual client based on the input parameters.

## Request

### Syntax

```
POST /api/virtual_clients/{id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
client | information of the virtual client being created | array | required

client array includes:

Name | Description | Type | Required
--- | --- | --- | ---
processors | number of processors | long | required
memory | memory in MB | long | required
audit_verify | the user wishes to send audit verification mails | 0 or 1 | optional


## Response

200 - OK

### Parameters

## Examples

### Sample Request

```
PUT /api/virtual_clients/3/?sid=2
PUT /api/virtual_clients/3.wir/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
   "client":{
  	 "processors":"5",
  	 "memory":"12288",
  	 "audit_verify":0
	}
}
```

### Sample Response

Successfully modified the virtual client

HTTP Status: 200 (OK)
