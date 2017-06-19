# (GET)/active-directory

## Description

Get current Active Directory configuration information.

## Request

### Syntax

```
GET /api/active-directory/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The user may optionally specify a system ID.  If none is defined, the Active Directory configuration is returned for the local system.

### Response

200 success

#### Parameters

Name | Description | Type | Returned
--- | --- | --- | ---
AD_AuthenticationEnabled | Whether or not AD Authentication is to be used ("Yes" or "No") | string | always
AD_UseSSL | Whether or not the AD server uses SSL | string | always
AD_Superuser | The group in the AD for Unitrends superusers | string | always
AD_Admin | The group in the AD for Unitrends administrative users | string | always
AD_Manage | The group in the AD for Unitrends manager users | string | always
AD_Monitor | The group in the AD for Unitrends monitor users | string | always
AD_ServerName | The name or IP of the AD server | string | always
AD_DomainName | The domain name of the AD server | string | always
AD_IP | IP Address of the AD server if in /etc/hosts | string | if in /etc/hosts


### Examples

#### Sample Request

```
GET /api/active-directory/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response
```
{
    "data": [
        {
            "description": "Indicates whether or not AD Authentication will be attempted (Yes/No)",
            "field": "AD_AuthenticationEnabled",
            "value": "No"
        },
        {
            "description": "Authenticate Active Directory user with SSL? (Yes/No)",
            "field": "AD_UseSSL",
            "value": "No"
        },
        {
            "description": "Domain group of users that can perform any appliance operation, including creating appliance users and appliance superusers.",
            "field": "AD_Superuser",
            "value": "Unitrends-Superuser"
        },
        {
            "description": "Domain group of users that can manage the appliance and also create other appliance users that are not superusers.",
            "field": "AD_Admin",
            "value": "Unitrends-Admin"
        },
        {
            "description": "Domain group of users that can monitor statuses, run reports, configure the appliance and run backups and restores.",
            "field": "AD_Manage",
            "value": "Unitrends-Monitor"
        },
        {
            "description": "Domain group of users that can only monitor the status and run reports. They cannot configure the appliance nor run backups or restores.",
            "field": "AD_Monitor",
            "value": "Unitrends-Monitor"
        },
        {
            "description": "",
            "field": "AD_ServerName",
            "value": ""
        },
        {
            "description": "",
            "field": "AD_DomainName",
            "value": ""
        }
    ],
    "timestamp": 1443025294
}


```