# (GET)/replicas/targets

## Description

Gets back the applicable targets to create a replica.

## Request

### Syntax

```
GET /api/replicas/targets/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
sid | System ID | int | optional

### Response

200 success

#### Parameters

Returns an array of possible restore targets, with each target defined as follows:

Index | Value | Type | Returned
--- | --- | --- | ---
id | target UUID | string | always
name | name of ESX server | string | always
parent_id | UUID of the vCenter to which ESX belongs | string | always
datastores | array of datastore information | array of arrays | always
- | datastore_identifier | ID of datastore | string
- | name | datastore name | string
- | mb_size | datastore size | long
- | mb_free | free space on datastore | long
groups | array of resource pools information | array of arrays | if exists
- | name | name of ESX server | string
- | VG | array of the resource pool and vApps info | array 
- | - | Key | string
- | - | Name | string
- | - | ParentKey | string
- | - | ParentType | int
- | - | Type | string ("0" or "1" based on whether resource pool or vApp)

### Example

```
GET /api/replicas/targets/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

```

{
  "targets": [
    {
      "id": "f4118e4b-2049-8501-a714-00259080c276",
      "name": "localhost.localdomain",
      "parent_id": "f4118e4b-2049-8501-a714-00259080c276",
      "datastores": {
        "datastore_identifier": "5694cd1f-53919450-fdf9-00259080c276",
        "name": "datastore2",
        "mb_size": 932146,
        "mb_free": 5673
      }
    }
  ],
  "timestamp": 1437685326
}

```