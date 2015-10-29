# (GET)/inventory/settings

## Description

Get the inventory settings for the node id of its children.  Return values may be different based on the type of node or application.

## Request

### Syntax

```
GET /api/inventory/settings/?sid={sid}
GET /api/inventory/{id}/settings?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
?sid={sid} | return only the settings of the current system | GET /inventory/1/settings?sid=1
/{id}/settings | return inventory settings starting at the defined node | GET /inventory/1/settings
- | default is "all" inventory settings starting at the top level node for the environment |


### Response

200 success

#### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
id | node ID | string| always
- | a hybrid ID composed of system ID, client ID or ESX UUID, app_id, and instance ID |
name | node name | string | always
app_name | application name | int | always
credential | credential associated with this item | 
type | node type | int | always
- | see [GET /inventory](get_inventory) for type list | |
retention | retention id | if available
- | id of retention policy, where 1 is typical  | 
- | N/A until GFS retention is available |
credentials | login credentials for this node if specified | array | always (empty if no credentials)
app_aware | indicates whether the node will be protected using | boolean | always
- | application aware guest processing | 
template | indicates whether this node is a template or not | boolean | always
is_standalone | indicates whether vm is standalone or on a cluster | boolean | always
cluster_name | if a cluster, name of cluster | string | always, may be ""


### Examples

#### Sample Request

```
GET /api/inventory/{id}/settings/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

GET /inventory/settings/?sid=1

```
{
    "settings": [
        {
                "credentials": {},
                "name": "aries-vdpu64", 
                "id": 1_3_4,
                "app_name": "VMware",
                "type": 2, 
                "app_aware":  false,
                "is_standalone": true,
        }
    ]
}




```
