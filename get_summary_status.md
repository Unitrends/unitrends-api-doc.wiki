# (GET)/summary/status

## Description

Get summary backup status information for the system on a daily basis for the specified number of days (default: 7).  The number of backup successes, failures, warnings, verifies, and in_progress backups are returned for each client or instance per day.

## Request

### Syntax

```
GET /api/summary/status
GET /api/summary/status/?days=4
GET /api/summary/status/?end=1492021007
GET /api/summary/status/?sid=1
GET /api/summary/status/?cid=2
GET /api/summary/status/?iid=4
GET /api/summary/status/?sync=1
GET /api/summary/status/?grandclient=true
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

The default time range is the past 7 days, although you can specify the number of days on the URL.  The end time default to "now", but you can specify an alternate end time (epoch).  You can return status for all clients or selected clients or instances with the cid and iid filter, respectively.  You can return status of replication (sync=1) or status of backups replicated on targets (grandclient=true).

### Response

200 success

#### Returns

The API returns an array of days elements, one for each day for which the report is run, with a formatted string "date" and a "day" array for each client/asset.  Each day array element contains the following properties.

Name | Description | Type | Returned
--- | --- | --- | ---
client_name | name of client | string | always
asset_name | name of instance/asset | string | if iid filtered
id | client ID | long | always
failures | # of failures for this day | long | always
in_progress| # of backups in progress at the time the API runs | long | always
successes | # of successes for this day | long | always
warnings | # of warningsfor this day | long | always
verify_failures | # of verify failures for this day | long | always
verify_in_progress | # of verifies in progress at the time the API runs  long | always
verify_successes | # of verify successes for this day | long | always

### Examples

#### Sample Request

```
GET api/summary/status/?days=2
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response
```
{
    "days": [
        {
            "date": "Apr 11 2017",
            "day": [
                {
                    "client_name": "Lisa-HVFree",
                    "failures": 0,
                    "id": 1,
                    "in_progress": 0,
                    "successes": 0,
                    "verify_failures": 0,
                    "verify_in_progress": 0,
                    "verify_successes": 0,
                    "warnings": 0
                },
                {
                    "client_name": "navgroup3",
                    "failures": 9,
                    "id": 37,
                    "in_progress": 0,
                    "successes": 1,
                    "verify_failures": 0,
                    "verify_in_progress": 0,
                    "verify_successes": 0,
                    "warnings": 0
                }
            ],
           "start_time": 1491883200
        },
        {
            "date": "Apr 12 2017",
            "day": [
                {
                    "client_name": "Lisa-HVFree",
                    "failures": 0,
                    "id": 1,
                    "in_progress": 0,
                    "successes": 0,
                    "verify_failures": 0,
                    "verify_in_progress": 0,
                    "verify_successes": 0,
                    "warnings": 0
                },
                {
                    "client_name": "navgroup3",
                    "failures": 2,
                    "id": 37,
                    "in_progress": 0,
                    "successes": 0,
                    "verify_failures": 0,
                    "verify_in_progress": 0,
                    "verify_successes": 0,
                    "warnings": 0
                }
             ],
            "start_time": 1491969600
        }
    ],
    "timestamp": 1492023269
}



```