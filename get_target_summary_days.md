# (GET)/summary/target-days/{type}

## Description

Get summary day information for replication for target systems.  The default number of days returned is 7, but it may be specified as well as a URL parameter.

This data is used to create graphical dashboard displays.

## Request

### Syntax

```
GET /api/summary/target-days/?days={days}    OR
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

By default, seven days of data are returned but this can be altered.  For example,

```
GET /api/summary/target-days/?days=3
```

will return replication target summary data for the past 3 days.  The valid range for days is 1-31.

### Response

200 success

#### Returns

The API returns an array of source appliances by name.  Each source array has an array of day elements, with one element per day.  Each array element contains the following items.  Each of the items in the days array is outlined as follows:

Name | Description | Type | Returned
--- | --- | --- | ---
replicating_speed | replication speed metrics from the target | array | always
replicating_size | replication size metrics as seen from the target | array | always
replicating_metrics | replication metrics as seen from the target | array | always
replicating_stats | replication successes and retries as seen from the target | array | always



##### Replicating Speed Table

Metric | Description | Type
--- | --- | ---
read | Total amount of data sent by source system | float
write | Total amount of data written by system | float
units | Transfer rate units, e.g., "Mb/sec"  | string
day | Associated day, formatted as YYYY-MM-DD (2014-08-12) | string


##### Replicating Size Table

Metric | Description | Type
--- | --- | ---
read | Total amount of data sent by source system | float
write | Total amount of data written by system | float
units | Total size units, e.g., "MB, GB, TB" | string
day | Associated day, formatted as YYYY-MM-DD (2014-08-12) | string


##### Replicating Metrics Table

Metric | Description | Type
--- | --- | ---
start_lag | Average lag between start of replication from end of backup| int
units | Transfer time, e.g., "seconds"  | string
protection_gap | Gap between time of backup on source and on target | int
day | Associated day, formatted as YYYY-MM-DD (2014-08-12) | string##### Replicating Metrics Table


##### Replicating Stats Table

Metric | Description | Type
--- | --- | ---
successes | Number of replication successes for the day | int
retries | Number of retries (failures) for the day | int
day | Associated day, formatted as YYYY-MM-DD (2014-08-12) | string



### Examples

#### Sample Request

```
GET api/summary/days/summary/target-days/?days=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response
```
{
    "data": {
        "UEB-CE-MDC": [
            {
                "replicating_speed": [
                    {
                        "day": "2015-09-10",
                        "read": 0,
                        "units": "B/s",
                        "write": 0
                    },
                    {
                        "day": "2015-09-11",
                        "read": 0,
                        "units": "B/s",
                        "write": 0
                    }
                ]
            },
            {
                "replicating_size": [
                    {
                        "day": "2015-09-10",
                        "read": 0,
                        "units": "B/s",
                        "write": 0
                    },
                    {
                        "day": "2015-09-11",
                        "read": 0,
                        "units": "B/s",
                        "write": 0
                    }
                ]
            },
            {
                "replicating_metrics": [
                    {
                        "day": "2015-09-10",
                        "protection_gap": 0,
                        "start_lag": 0,
                        "units": "seconds"
                    },
                    {
                        "day": "2015-09-11",
                        "protection_gap": 0,
                        "start_lag": 0,
                        "units": "seconds"
                    }
                ]
            },
            {
                "replicating_stats": [
                    {
                        "day": "2015-09-10",
                        "successes": 22,
                        "retries": 4
                    },
                    {
                        "day": "2015-09-11",
                        "successes": 13,
                        "retries": 0
                    }
                ]
            }
        ]
    },
    "timestamp": 1441946952

}

```