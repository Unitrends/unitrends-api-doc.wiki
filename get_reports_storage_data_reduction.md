# (GET)/reports/storage/data_reduction  _or_ (GET)/reports/storage_data_reduction

## Description

Returns a history of data reduction for the specified range of days or a default date range.

## Request

### Syntax

```
GET /api/reports/storage/data_reduction/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters are as described in the overall reports API, [here](get_reports).  The data will return in ascending order by date.

### Response

200 success

#### Parameters
Index | Value | Type | Returned
--- | --- | --- | ---
date | formatted date | string | always
compressed | compression ratio | float | always
dedup | deduplication ratio | float | always
data_reduction | overall data reduction ratio, factoring in both | float | always
 | deduplication and compression
system_name | System Name | string | always


### Example

#### Sample Request

```
GET /api/reports/system/update_history/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

```

{
    "start": 1,
    "count": 3,
    "total": 3,
    "data": [
        {
            "date": "10/03/2014",
            "compressed": 2.1,
            "dedup": 3.2,
            "data_reduction", 3.71
        },
        {
            "date": "10/04/2014",
            "compressed": 0.0,
            "dedup": 3.12,
            "data_reduction", 3.70
        },
        {
            "date": "10/05/2014",
            "compressed": 1.8,
            "dedup": 3.11,
            "data_reduction", 3.62
        }
    ]
}



```