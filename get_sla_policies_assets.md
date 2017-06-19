# (GET)/sla-policies/assets

## Description

Returns a list of assets and the policy by which they are protected

## Request

### Syntax

```
GET /api/sla-policies/assets
GET /api/sla-policies/assets/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
/{id}| return only the SLA Policy specified by id | GET /api/sla-policy/2

## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
id | instance/asset id | string | always
asset_name | name of protected asset | string | always
client_name | name of client associated with this asset | string | if applicable
client_id | id of cliend associated with this asset | int | if applicable
system_name | system name | string | always
policy_id | id of policy for this asset | string | always
policy_name | policy name | string | always
incl_list | inclusion list for this instance | array  of strings | depends on asset type
excl_list | exclusion list for this instance | array of strings | depends on asset type


## Examples

### Sample Request

```
GET /api/sla-policies/assets/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

HTTP Status 200 (OK)

```

{
    "data": [
        {
            "client_name": "localhost.localdomain",
            "excl_list": [
                "[datastore1] UEB-Restore/Unitrends_Backup_VMDK.vmdk"
            ],
            "id": 148,
            "name": "UEB-Restore",
            "policy_id": "5",
            "policy_name": "VMware",
            "primary_name": "UEB-Restore",
            "secondary_name": "UEB-Restore",
            "system_name": "Lisa-HVFree"
        },
        {
            "client_name": "hyper-v-2012",
            "id": 54,
            "name": "Win-Exchg-2013-AD-242",
            "policy_id": "3",
            "policy_name": "Bronze",
            "primary_name": "Win-Exchg-2013-AD-242",
            "system_name": "Lisa-HVFree"
        },
        {
            "asset_name": "exch",
            "client_id": 121,
            "id": 331,
            "name": "exch",
            "policy_id": "7",
            "policy_name": "Silver",
            "system_name": "Lisa-HVFree"
        },
        {
            "asset_name": "navgroup4",
            "client_id": 172,
            "id": 390,
            "name": "navgroup4",
            "policy_id": "6",
            "policy_name": "Srv2",
            "system_name": "Lisa-HVFree"
        }
    ],
    "timestamp": 1489740686
}


```