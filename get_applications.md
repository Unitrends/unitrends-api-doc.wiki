# (GET)/applications

## Description

Get information on the applications of the specified client.

## Request

### Syntax

```
GET /api/applications/?client_id={cid}&sid={sid}

Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Filter | Description | Required | Example
---- | ---- | ----
client_id | return only the applications on the client | required | GET /api/applications/?client_id=42
sid | return applications for specified system id | optional | GET /api/applications/?client_id=23&sid=1
uuid | return info of VMs on the ESX server specified by uuid | optional | GET /api/applications/?client_id=4&uuid=49434d53-0200-9061-2500-61902500c398
grandclient | returns info of the replicated client's applications | optional | GET /api/applications/?client_id=23&sid=1&grandclient=true

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
client_id | client ID | int | always
client_name | client name | string | always
grandclient | whether replicated client | boolean | always
applications | array of applications info | array | always

applications array contains:

Index | Value | Type | Returned
--- | --- | --- | ---
id | application ID | int | always
name | application name | string | always
description | application description | string | always
children | array of databases/VMs | array | if exists

children array contains:

Index | Value | Type | Returned
--- | --- | --- | ---
id | instance ID | int | always
name |  instance name | string | always
is_encrypted | whether instance is encrypted | boolean | always
client_id | client ID | int | always
uuid | uuid of the ESX server | string | if applicable
is_system_db | whether system database | boolean | only in case of SQL databases
asset_type | type of instance, e.g., Exchange, SQL | always
system_id | system ID | int | always
system_name | system name | string | always


## Examples

### Sample Request

```
GET /api/applications/?client_id=16&sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```

{
    {
  "data": [
    {
      "client_id": 16,
      "client_name": "Exchange2007",
      "grandclient": false,
      "applications": [
        {
          "id": 1,
          "name": "file-level",
          "description": "file-level"
        },
        {
          "id": 3,
          "name": "Exchange 2007",
          "description": "Exchange 2007",
          "children": [
            {
              "id": 200,
              "name": "First Storage Group",
              "is_encrypted": false,
              "client_id": 16,
              "asset_type": "Exchange",
              "system_id": 1,
              "system_name": "Recover-822"
            },
            {
              "id": 201,
              "name": "Second Storage Group",
              "is_encrypted": false,
              "client_id": 16,
              "asset_type": "Exchange",
              "system_id": 1,
              "system_name": "Recovery-822"
            }
          ]
        },
        {
          "id": 21,
          "name": "SQL Server 2005",
          "description": "SQL Server 2005",
          "children": [
            {
              "id": 202,
              "name": "SBS2008-UT\MICROSOFT##SSEE::master",
              "is_encrypted": false,
              "client_id": 16,
              "asset_type": "SQL Server",
              "is_system_db": true,
              "system_id": 1,
              "system_name": "Recovery-822"
            },
            {
              "id": 203,
              "name": "SBS2008-UT\MICROSOFT##SSEE::model",
              "is_encrypted": false,
              "client_id": 16,
              "asset_type": "SQL Server",
              "is_system_db": true,
              "system_id": 1,
              "system_name": "Recovery-822"
            },
            {
              "id": 204,
              "name": "SBS2008-UT\MICROSOFT##SSEE::msdb",
              "is_encrypted": false,
              "client_id": 16,
              "asset_type": "SQL Server",
              "is_system_db": true,
              "system_id": 1,
              "system_name": "Recovery-822"
            },
            {
              "id": 205,
              "name": "SBS2008-UT\MICROSOFT##SSEE::SharePoint_Config_29c26fca-17b8-48c1-9704-b869932abcb6",
              "is_encrypted": false,
              "client_id": 16,
              "asset_type": "SQL Server",
              "is_system_db": false,
              "system_id": 1,
              "system_name": "Recover-822"
            }
          ]
        },
        {
          "id": 110,
          "name": "SharePoint 2007",
          "description": "SharePoint 2007",
          "children": [
            {
              "id": 215,
              "name": "Farm",
              "is_encrypted": false,
              "client_id": 16,
              "asset_type": "SharePoint",
              "system_id": 1,
              "system_name": "Recovery-822"
            }
          ]
        }
      ]
    }
  ],
  "timestamp": 1444071810
}

```
