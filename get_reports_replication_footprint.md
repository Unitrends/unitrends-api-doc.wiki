# (GET)/reports/replication/footprint _or_ (GET)/reports/replication_footprint

## Description

This report runs on a replication target and returns information regarding the disk space occupied by each replicating source.

## Request

### Syntax

```
GET /api/reports/replication/footprint
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

None.  This API does not accept an sid, as it runs only on the appliance to which the user has logged in, and only returns data for a replication target.

## Response

200 success

### Parameters

For JSON object returns, the report returns the following information.

Index | Value | Type | Returned
--- | --- | --- | ---
local_system_name | the name of the replication target (the local system) | string | always
local_system_version | the version of the software on this target | string | always
report_date | the date the report was generated | string | always
replicated_systems | information describing each replicating source | array | always

The replicated_systems array includes the following properties:

Index | Value | Type | Returned
--- | --- | --- | ---
system_name | the name of the replication source system | string | always
data_size | the size of the data and any extra information | string | always

## Example

### Sample Request

```
GET /api/reports/replication_footprint
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```

{
    "local_system_name": "REST_API_UEB",
    "local_system_version": "9.0.0-0.20141112004.CentOS6",
    "report_date": "Thu Nov 20 11:12:31  2014",
    "replicated_systems": [
         {
              "system_name": "Source_1",
              "data_size": "72.746 MB (Warning! Errors found when gathering data)"
         },
         {
              "system_name": "Source_2",
              "data_size": "140.325 MB"
         }
    ]
}


```

