# (GET)/reports/storage/status _or_ (GET)/reports/storage_status

## Description

Returns status and details of all attached storage for all systems or the specified system.

## Request

### Syntax

```
GET /api/reports/storage/status/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters are as described in the overall reports API, [here](get_reports).

### Response

200 success

#### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
system_id | id of system | int | always
system_name | name of system on which the storage resides | string | always
id | storage id | int | always
name | storage name | string | always
is_default | the default storage for backup jobs | boolean | always
type | type of storage | string | always
- | internal/direct-attached disks |
- | iSCSI |
- | FC |
- | AOE |
- | NAS |
protocol | for a NAS, NFS or CIFS | string | always, may be blank if not applicable
usage | storage usage on the system | string | always
- | backup, archive, source | string | always
online | storage is online or not | boolean | always
status | status of storage | string | always
- | "online", "offline", "pending", "deleting", "expanding"
mb_size | size in MB | long | always
mb_free | free size in MB | long | always
mb_used | used size in MB | long | always
average_write_speed*** | formatted string of write speed | string | always, not 1st Phase
average_written_daily*** | daily amount of writes | string | always, not 1st Phase
daily_change_rate*** | formatted string of daily change rate of the data | string | always, not 1st Phase
daily_growth_rate | formatted string of daily data growth rate | string | always
dedup | dedup ratio, formatted as a string | string | always
- | this will be the same for all storage with usage _backup_ |
- | this will be "N/A" for archiving until deduplicated archiving is supported |
- | this will be "N/A" for storage with usage _source_ |
effective_size*** | effective size based on dedup ratio | string | always, not 1st Phase
alerts | array of alert information, array fields the same as [(GET)/alerts](get_alerts) | array, may be empty
size_history | array of size information, array fields follow | array, may be empty
- | day - string of day |
- | mb_size for that day
- | mb_free for that day
- | mb_used for that day

*** This information is not returned in the first phase of the API.


### Example

#### Sample Request

```
GET /api/reports/storage/storage_status
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```
{
  "count": 1,
  "total": 1,
  "start": 1,
  "data": [
    {
      "system_id": 1,
      "system_name": "REST_API_UEB",
      "id": 1,
      "name": "Internal",
      "is_default": false,
      "type": "Internal",
      "protocol": "",
      "usage": "backup",
      "online": true,
      "status": "online",
      "mb_size": 142010,
      "mb_free": 141181,
      "mb_used": 829,
      "daily_growth_rate": "7.00 Mb",
      "dedup": "N\/A",
      "alerts": [
        {
          "created": "2014-12-04T13:42:39-05:00",
          "id": 252,
          "message": "External Storage: Internal is Online",
          "resolved": true,
          "severity": "notice",
          "system_id": 1,
          "sname": "REST_API_UEB",
          "source_id": 6,
          "source_name": "Disk",
          "updated": "2014-12-10T11:01:55-05:00"
        }
      ],
      "size_history": [
        {
          "day": "2014-11-11",
          "mb_size": 0,
          "mb_used": 0,
          "mb_free": 0
        },
        {
          "day": "2014-11-12",
          "mb_size": 0,
          "mb_used": 0,
          "mb_free": 0
        },
        {
          "day": "2014-11-13",
          "mb_size": 0,
          "mb_used": 0,
          "mb_free": 0
        },
        {
          "day": "2014-11-14",
          "mb_size": 0,
          "mb_used": 0,
          "mb_free": 0
        },
        {
          "day": "2014-11-15",
          "mb_size": 0,
          "mb_used": 0,
          "mb_free": 0
        },
        {
          "day": "2014-11-16",
          "mb_size": 0,
          "mb_used": 0,
          "mb_free": 0
        },
        {
          "day": "2014-11-17",
          "mb_size": 0,
          "mb_used": 0,
          "mb_free": 0
        },
        {
          "day": "2014-11-18",
          "mb_size": 0,
          "mb_used": 0,
          "mb_free": 0
        },
        {
          "day": "2014-11-19",
          "mb_size": 0,
          "mb_used": 0,
          "mb_free": 0
        },
        {
          "day": "2014-11-20",
          "mb_size": 0,
          "mb_used": 0,
          "mb_free": 0
        },
        {
          "day": "2014-11-21",
          "mb_size": 0,
          "mb_used": 0,
          "mb_free": 0
        },
        {
          "day": "2014-11-22",
          "mb_size": 0,
          "mb_used": 0,
          "mb_free": 0
        },
        {
          "day": "2014-11-23",
          "mb_size": 0,
          "mb_used": 0,
          "mb_free": 0
        },
        {
          "day": "2014-11-24",
          "mb_size": 0,
          "mb_used": 0,
          "mb_free": 0
        },
        {
          "day": "2014-11-25",
          "mb_size": 0,
          "mb_used": 0,
          "mb_free": 0
        },
        {
          "day": "2014-11-26",
          "mb_size": 0,
          "mb_used": 0,
          "mb_free": 0
        },
        {
          "day": "2014-11-27",
          "mb_size": 0,
          "mb_used": 0,
          "mb_free": 0
        },
        {
          "day": "2014-11-28",
          "mb_size": 0,
          "mb_used": 0,
          "mb_free": 0
        },
        {
          "day": "2014-11-29",
          "mb_size": 0,
          "mb_used": 0,
          "mb_free": 0
        },
        {
          "day": "2014-11-30",
          "mb_size": 0,
          "mb_used": 0,
          "mb_free": 0
        },
        {
          "day": "2014-12-01",
          "mb_size": 0,
          "mb_used": 0,
          "mb_free": 0
        },
        {
          "day": "2014-12-02",
          "mb_size": 0,
          "mb_used": 0,
          "mb_free": 0
        },
        {
          "day": "2014-12-03",
          "mb_size": 142010,
          "mb_used": 774,
          "mb_free": 141236
        },
        {
          "day": "2014-12-04",
          "mb_size": 142010,
          "mb_used": 780,
          "mb_free": 141230
        },
        {
          "day": "2014-12-05",
          "mb_size": 142010,
          "mb_used": 789,
          "mb_free": 141221
        },
        {
          "day": "2014-12-06",
          "mb_size": 142010,
          "mb_used": 798,
          "mb_free": 141211
        },
        {
          "day": "2014-12-07",
          "mb_size": 142010,
          "mb_used": 808,
          "mb_free": 141201
        },
        {
          "day": "2014-12-08",
          "mb_size": 142010,
          "mb_used": 817,
          "mb_free": 141193
        },
        {
          "day": "2014-12-09",
          "mb_size": 142010,
          "mb_used": 825,
          "mb_free": 141185
        },
        {
          "day": "2014-12-10",
          "mb_size": 142010,
          "mb_used": 829,
          "mb_free": 141181
        }
      ]
    }
  ],
  "timestamp": 1418227841
}



```
