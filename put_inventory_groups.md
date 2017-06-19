# (PUT)/inventory/nav-groups

## Description

Updates the inventory groups to the input specified in the payload.  The payload must be of the form returned by [(GET)/inventory/nav-groups](get_inventory_groups), and the user must ensure that it is well formed, i.e, the API just updates the groups in the database but does not perform any sanity checks on them, and all groups must be passed in for writing at once.  **For that reason, extreme care should be taken when using this API**

## Request

### Syntax

```
PUT /api/inventory/nav-groups
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

No URL parameters, but payload must be of a set of valid groups, as returned by [(GET)/inventory/nav-groups](get_inventory_groups)

### Response

200 success

### Examples

#### Sample Request

```
PUT /api/inventory/nav-groups
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

With payload

```
{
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
    }
}


```

### Sample Response

```
HTTP 200 (OK) on success

```

Failure to update the groups in the NVP table will return HTTP Status 500 with a result object with an error message and KB link as defined [here](API-Document#result-format).