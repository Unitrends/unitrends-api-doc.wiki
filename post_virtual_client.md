# (POST)/virtual_client

## Description

Creates a virtual client based on the input parameters.

## Request

### Syntax

```
POST /api/virtual_clients/?sid={sid}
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
client_id | client id | long | required
processors | number of processors | long | required
memory | memory in MB | long | required
efi | boot configuration | string | required
- | "Yes" - EFI BIOS |
- | "No" - PCI-BIOS |
- | "Unknown" - older version of client or backup w/o this token |
- | "Unknown" defaults to PCI-BIOS |
disks | disk IDs | comma separated string | required
include | volumes to include in a comma-separated list | string | required
exclude | comma separated list to exclude | string | required
instances | instances to include | comma separated string | optional
audit_verify | the user wishes to send audit verification mails
hypervisor_info | the hypervisor information | array | required
network_info | network information | array | required

hypervisor_info array includes:

Name | Description | Type | Required
--- | --- | --- | ---
vm_name | Name of VM being created | string | required
vm_location | datastore or path where VM would be created | string | required
esx_host | ESX UUID of the ESX server | string | if WIR on VMware
hyperv_host | client is of Hyper-V server where VM is hosted | long | if WIR on Hyper-V
pool | resource key pool | string | optional for VMware

network_info array includes:

Name | Description | Type | Required
--- | --- | --- | ---
switch | name of network switch | string | required
gateway | gateway of virtual client | string | required
subnet | subnet of virtual client | string | required
ip_addr | static IP address of the virtual client | string | required


## Response

201 - Created

### Parameters

## Examples

### Sample Request

```
POST /api/virtual_clients/?sid=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
   "client":{
  	 "client_id":"5",
  	 "processors":"5",
  	 "memory":"12288",
  	 "audit_verify":"0",
  	 "disks":"100,500",
  	 "boot":"0",
  	 "include":"UnmountedVol:\/{0eb2efcf-f5e9-11e3-80b4-806e6f6e6963}\/,Q:\/,C:\/",
  	 "efi":"No",
  	 "hypervisor_info":{
  		"vm_name":"Unitrends_BoltVTA",
  		"vm_location":"datastore3 (2)",
  		"esx_host":"49434d53-0200-909a-2500-9a902500e3ce"
		},
  	 "network_info":{
    	       "switch":"VM Network",
    	       "ip_addr":"192.168.170.135",
    	       "subnet":"255.255.255.0",
    	       "gateway":"192.168.170.1"
  		}
	}
}
```

### Sample Response

Successfully created a new virtual client, and its id is 26.

HTTP Status: 201 (Created)

Result Object:
```
{
   "result": [
       {
           "id": 26
       }
   ]
}

```