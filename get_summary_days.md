# (GET)/summary/days/{type}

## Description

Get summary day information for the system for the backup, restore, replication, and archive subsystems.  If no types are specified, all metric data is returned for backup, restore, replication, and archiving.  If the type is specified, only those types are returned.  The default number of days returned is 7, but it may be specified as well as a URL parameter.

This data is used to create graphical dashboard displays.

## Request

### Syntax

```
GET /api/summary/days    OR
GET /api/summary/days/?days=7
GET /api/summary/days/backup OR
GET /api/summary/days/replication/?days=14 OR
GET /api/summary/days/restore OR
GET /api/summary/days/archive
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The days are specified as a filter on the type, in the URL.  By default, seven days of data are returned.  For example,

```
GET /api/summary/days/backup/?days=3
```

will return backup data for the past 3 days.  The valid range for days is 1-31.

### Response

200 success

#### Returns

The API returns an array of elements, with one element per day.  Each array element contains the following six items.  Each of the items is an array that will be further defined in separate tables.

Name | Description | Type | Returned
--- | --- | --- | ---
backup_speed | backup speed metrics | array [here](#backup-speed-table) | always
backup_size | backup data size metrics for data read, written, and compressed | array [here](#backup-size-table) | always
backup_data_speed | backup speed metrics for data read, written, and compressed | array [here](#backup-data-speed-table)| always
replication_speed | replication speed metrics for data read and written | array [here](#replication-speed-table) | always
replication_size | replication size metrics for data read and written | array [here](#replication-size-table) | always
replication_metrics | replication gap metrics from backup to replication | array [here](#replication-metrics-table) | always
replication_stats| replication statistics per day including successes and retries | array [here](#replication-stats-table) | always
restore_speed | restore speed metrics | array [here](#restore-speed-table) | always
archive_speed | archive speed metrics | array [here](#archive-speed-table) | always


##### Backup Speed Table

Metric | Description | Type
--- | --- | ---
avg_speed | Total size / total elapsed backup time | float
units | Transfer rate units, e.g., "Mb/sec"  | string
avg_time | Time in seconds / number of jobs completing that day | int
day | Associated day, formatted as YYYY-MM-DD (2014-08-12) | string


##### Backup Size Table

Metric | Description | Type
--- | --- | ---
read | Total amount of data sent by agent | float
write | Total amount of data written by system (includes compressed & uncompressed) | float
compress | Total amount of compressed data | float
units | Total size units, e.g., "MB, GB, TB" | string
day | Associated day, formatted as YYYY-MM-DD (2014-08-12) | string


##### Backup Data Speed Table

Metric | Description | Type
--- | --- | ---
read | Total amount of data sent by agent / total read time | float
write | Total amount of data written by system / total write time (includes compressed & uncompressed) | float
compress | Total compressed data / total time compressing | float
units | Transfer rate units, e.g., "Mb/sec"  | string
day | Associated day, formatted as YYYY-MM-DD (2014-08-12) | string


##### Replication Speed Table

Metric | Description | Type
--- | --- | ---
read | Total amount of data read by source / total replication read time | float
write | Total amount of data written by target / total replication write time | float
units | Transfer rate units, e.g., "Mb/sec"  | string
day | Associated day, formatted as YYYY-MM-DD (2014-08-12) | string


##### Replication Size Table

Metric | Description | Type
--- | --- | ---
read | Total amount of data sent by source system | float
write | Total amount of data written by system | float
units | Total size units, e.g., "MB, GB, TB" | string
day | Associated day, formatted as YYYY-MM-DD (2014-08-12) | string


##### Replication Metrics Table

Metric | Description | Type
--- | --- | ---
start_lag | Average lag between start of replication from end of backup| int
units | Transfer time, e.g., "seconds"  | string
protection_gap | Gap between time of backup on source and on target | int
day | Associated day, formatted as YYYY-MM-DD (2014-08-12) | string##### Replicating Metrics Table


##### Replication Stats Table

Metric | Description | Type
--- | --- | ---
successes | Number of replication successes for the day | int
retries | Number of retries (failures) for the day | int
day | Associated day, formatted as YYYY-MM-DD (2014-08-12) | string


##### Restore Speed Table

Metric | Description | Type
--- | --- | ---
avg_speed | Total size / total elapsed restore time | float
units | Transfer rate units, e.g., "Mb/sec"  | string
avg_time | Time in seconds / number of jobs completing that day | int
day | Associated day, formatted as YYYY-MM-DD (2014-08-12) | string


##### Archive Speed Table

Metric | Description | Type
--- | --- | ---
avg_speed | Total size / total elapsed time for archive jobs | float
units | Transfer rate units, e.g., "Mb/sec"  | string
avg_time | Time in seconds / number of jobs completing that day | int
day | Associated day, formatted as YYYY-MM-DD (2014-08-12) | string

### Examples

#### Sample Request

```
GET api/summary/days/?days=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response
```
{
    "data": [
        {
            "backup_speed": [
                {
                    "avg_speed": 710.45000000000005,
                    "avg_time": 3636,
                    "day": "2015-09-22",
                    "units": "B/s"
                },
                {
                    "avg_speed": 25.620000000000001,
                    "avg_time": 7246,
                    "day": "2015-09-23",
                    "units": "B/s"
                }
            ]
        },
        {
            "backup_size": [
                {
                    "compress": 2.3500000000000001,
                    "day": "2015-09-22",
                    "read": 14.779999999999999,
                    "units": "MB",
                    "write": 2.3500000000000001
                },
                {
                    "compress": 0.029999999999999999,
                    "day": "2015-09-23",
                    "read": 0.53000000000000003,
                    "units": "MB",
                    "write": 0.029999999999999999
                }
            ]
        },
        {
            "backup_data_speed": [
                {
                    "compress": 401.60000000000002,
                    "day": "2015-09-22",
                    "read": 82.260000000000005,
                    "units": "KB/s",
                    "write": 401.60000000000002
                },
                {
                    "compress": 8.5399999999999991,
                    "day": "2015-09-23",
                    "read": 5.04,
                    "units": "KB/s",
                    "write": 8.5399999999999991
                }
            ]
        },
        {
            "replication_speed": [
                {
                    "day": "2015-09-22",
                    "read": 6.7199999999999998,
                    "units": "GB/s",
                    "write": 0.01
                },
                {
                    "day": "2015-09-23",
                    "read": 0.92000000000000004,
                    "units": "GB/s",
                    "write": 0.01
                }
            ]
        },
        {
            "replication_size": [
                {
                    "day": "2015-09-22",
                    "read": 6.7199999999999998,
                    "units": "GB/s",
                    "write": 5.4100000000000001
                },
                {
                    "day": "2015-09-23",
                    "read": 3.6699999999999999,
                    "units": "GB/s",
                    "write": 1.9399999999999999
                }
            ]
        },
        {
            "replication_metrics": [
                {
                    "day": "2015-09-22",
                    "protection_gap": 8668.7999999999993,
                    "start_lag": 8553.6000000000004,
                    "units": "seconds"
                },
                {
                    "day": "2015-09-23",
                    "protection_gap": 25850.560000000001,
                    "start_lag": 25786.110000000001,
                    "units": "seconds"
                }
            ]
        },
        {
            "replication_stats": [
                {
                    "day": "2015-09-22",
                    "retries": 0,
                    "successes": 5
                },
                {
                    "day": "2015-09-23",
                    "retries": 0,
                    "successes": 9
                }
            ]
        },
        {
            "restore_speed": [
                {
                    "avg_speed": 0,
                    "avg_time": 0,
                    "day": "2015-09-22",
                    "units": "B/s"
                },
                {
                    "avg_speed": 0,
                    "avg_time": 0,
                    "day": "2015-09-23",
                    "units": "B/s"
                }
            ]
        },
        {
            "archive_size": [
                {
                    "day": "2015-09-22",
                    "units": "B",
                    "write": 0
                },
                {
                    "day": "2015-09-23",
                    "units": "B",
                    "write": 0
                }
            ]
        },
        {
            "archive_speed": [
                {
                    "avg_speed": 0,
                    "avg_time": 0,
                    "day": "2015-09-22",
                    "units": "B/s"
                },
                {
                    "avg_speed": 0,
                    "avg_time": 0,
                    "day": "2015-09-23",
                    "units": "B/s"
                }
            ]
        }
    ],
    "timestamp": 1443029847
}


```