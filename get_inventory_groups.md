# (GET)/inventory/nav-groups

## Description

Get the navigational groups that are defined on the appliance, used when grouping assets in the inventory. Navigational group information is stored in the local appliance NVP table so no sid is required/used.

## Request

### Syntax

```
GET /api/inventory/nav-groups
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

### Response

200 success

#### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
inventory| inventory is present  | boolean | always, should be true
navgroup | navigational groups  | array | always, may be empty if no groups are defined.


navgroups are defined as follows:

Index | Value | Type | Returned
--- | --- | --- | ---
defaultColor | a default color for the groups | string | always, "-1" if no default
defaultUsers | a default users for the groups | array | always, may be empty
group | array of group definitions | array | always, may be empty


Each group is defined as follows:

Index | Value | Type | Returned
--- | --- | --- | ---
@attributes | attributes for this group | object | always
 | color | string | group color
 | id | UUID string | group ID
 | name | string | group name
 | treeParentID | string | ID of the parent in the inventory tree
childIDs | IDs of children for the group | array | always, may be empty
 | child | string or array | string ID or array of string IDS of children


### Examples

#### Sample Request

```
GET /api/inventory/nav-groups
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

GET /inventory/nav-groups

```
{
    "inventory": true,
    "navgroup": {
        "defaultColor": "-1",
        "defaultUsers": [],
        "group": [
            {
                "@attributes": {
                    "color": "#325878",
                    "id": "05488DD3-79B9-44D2-A281-233C16AC604A",
                    "name": "new-top-level",
                    "treeParentID": "1",
                    "users": "1,36"
                },
                "childIDs": {
                    "child": [
                        "1.35.1.39",
                        "1.38.40.4c4c4544-0033-5610-8038-b5c04f333832"
                    ]
                }
            },
 
...

            {
                "@attributes": {
                    "color": "#204363",
                    "id": "B5115152-F5EC-48CC-9282-6DFBF8D05192",
                    "name": "parent-client-group",
                    "treeParentID": "1.39.1.53",
                    "users": "1,36"
                },
                "childIDs": {
                    "child": "1.39.51"
                }
            }
        ]
    },
    "timestamp": 1460056946
}



```
