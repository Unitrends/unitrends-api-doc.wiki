# (GET)/license/request

## Description

Gets information needed to request a license for the specified system, returning a URL to the Unitrends registration page and a registration object.  The API gathers information that is needed to be passed to the registration URL via POST, such as MAC address and Asset Tag.  To enact the registration page, the caller must open the URL, passing the object via POST.

This API is designed to function with software that comes with a trial license at download time and supports online registration, like the UEB.

For a Recovery Series appliance, where the license is registered at imaging time, this API returns the URL to the products page and an empty registration object.

## Request

### Syntax

```
GET /api/license/request/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

## Response

### Parameters


Index | Value | Type | Returned
--- | --- | --- | ---
link | URL to registration page or products page  | string | always
registration | array of registration information | array | always, may be empty

The registration object has the following fields:

Index | Value | Type | Returned
--- | --- | --- | ---
Appliance | name of appliance | string | always
ApplianceType | type of appliance | string | always
- | DPU (source) | |
- | DPV (target) | |
- | DPU/DPV (source/target) | |
AssetTag | system asset tag | string | always
Class | license class | string | always
ClientLock | client lock, same as host ID | string | always
Clients | number of licensed clients, or unlimited | string | always
Comment | license comment | string | if present, could be ""
DaemonHost | hostname of system | string | always
DaemonHostID | host id of system, MAC Address | string | always
DaemonIP | not used, legacy | string | always
Description | license description | string | always
ExpirationDate | date of license expiration, or never | string | always
FeatureString | license feature string | string | always
FriendlyFeature | a nicely formatted feature string | string | always
InstallDate | date the system was installed, as a string | string | always
IP | IP address of system | string | always
Key | current license key | string | always
LicensedCapacity | current licensed capacity or max backup as a string | string | always
Memory | string formatted memory | string | always
MemoryGB | memory in GB | float | always
Name | system name | string | always
OS | system OS | string | always
ProcessorCache | processor cache size as string | string | always
ProcessorCores | number of cores | long | always
ProcessorFrequency | frequency formatted as string | string | always
ProcessorType | type of processor | string | always
Product | name of product (legacy), typically 'BP' | string | always
Reserve | customer reserved size | long | always
SerialNumber | license serial number, typically 'D15000' | string | always
Type | License type, typically "Full" | string | always
Users | license number of users as a string, typically "0" (not limited) | string | always
UserString | user string in license, typically "150" | string | always
VendorInformation | vendor information | string | always
Version | product version as a string | string | always
VF | space reserved for failover | long | always




## Examples

### Sample Request

```
GET /api/license/request/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response
```

{
    "request": {
        "link": "http://registration.unitrends.com",
        "registration": {
            "Appliance": "Recovery-300",
            "ApplianceType": "DPU/DPV",
            "AssetTag": "R4-101-11004",
            "Class": "PHY",
            "ClientLock": "001cc07d745c",
            "Clients": "Unlimited",
            "Comment": "Unitrends",
            "DaemonHost": "Recovery-300",
            "DaemonHostID": "001cc07d745c",
            "DaemonIP": "2632",
            "Description": "Enterprise Edition with Physical Unit",
            "ExpirationDate": "never",
            "FeatureString": "J=120,D2D=1100G,RC=1100G,VC=1100G,AB,IAB=100,CSS,MUX=10,DPL,ENC,ADX",
            "FriendlyFeature": "1100G Cross Vault, Encryption, Archiving",
            "IP": "192.168.231.152",
            "InstallDate": "Wed 09 May 2012 08:38:09 AM EDT",
            "Key": "a01aa2b9dcd9551f3a96dd1d7979d25c20e6cc11",
            "LicensedCapacity": "The Maximum backup value for this system is not available.",
            "Memory": "3.885 GB",
            "MemoryGB": 3.8849999999999998,
            "Name": "Sonja300",
            "OS": "CentOS5 5",
            "ProcessorCache": "6144 KB",
            "ProcessorCores": 2,
            "ProcessorFrequency": "2.999878 GHz",
            "ProcessorType": "Intel(R) Core(TM)2 Duo CPU E8400 @ 3.00GHz",
            "Product": "BP",
            "Reserve": 0,
            "SerialNumber": "D15000",
            "Type": "FULL",
            "UserString": "150",
            "Users": "0",
            "VF": 275,
            "VendorInformation": "http://www.unitrends.com/",
            "Version": "6.3.0-0.2012050903"
        }
    }
}

```
A failed license request API will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format)
