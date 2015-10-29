# (GET)/archive/sets
# (GET)/archive/sets/id

## Description

If no set id is specified, returns the list of archive sets that are in the specified system's catalog (or all system catalogs if no system id is specified).  These archive sets are a result of either an import or from archive joborders that ran on the system.  This list represents what the user has available from which to restore, or what has been previously archived.

If an individual set is requested, additional information is returned, as outlined below.

### Request

### Syntax

```
GET /api/archive/sets/?sid={sid}
GET /api/archive/sets/{id}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
start_day | date on which to start getting archive sets in mm/dd/yyyy format | string | optional
end_day | date on which to end getting archive sets, in mm/dd/yyyy format | string | optional
- | if start_day and end_day are the same, sets for just that one day are returned |
media | only return results for the media target by name | string | optional

## Response

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
id | archive set id | long | always
description | description of the set | string | always, may be ""
date | formatted date/time the archive set was generated | string | always
- | e.g., "09/19/2014  03:13:07AM" |
status | status of the set | string | always
- | Success |
- | Warning |
- | Failure |
- | Archive in Progress |
- | Import in Progress |
available | is the archive still available? | boolean | always
- | it may be unavailable due to re-use of archive media. |
- | there may be false positives, e.g., the media has been lost, |
- | but no false negatives |
- | useful to indicate current archives on rotational media |
is_imported | was this archive set imported to this system | boolean | if GET /archive/sets/{id}
elapsed_time | formatted string of elapsed time of archive job | string | for non-imported archives
- | | | and if GET /archive/sets/{id}
media_serials | comma-separated list of serial numbers, may be 4 on an Recovery Archive | string | if GET /archives/sets/{id}
media_label | label on the media | string | always, may be ""
originating_asset | asset tag of system from which archive was created | if GET /archive/sets/{id}
- | useful if imported from another system |
profile | profile for the archive job | array |  if GET /archive/sets/{id}
barcodes | barcode information | array | only for tapes and if GET /archive/sets/{id}
- | these barcodes are in the same order as the media_serials with the |
- | position as index and barcode as value |
- | if no barcodes, the array is empty|

The archive profile, returned for a specific archive set when GET /archive/sets/{id} is called,  is defined as follows:

Index | Value | Type | Returned
--- | --- | --- | ---
description | description of the archive job | string | always, may be ""
target | name of media which is the target of the archive job | string | always
start_date | formatted date/time for which the archive range starts | string | always
end_date | formatted date/time for which the archive range ends | string | always
clients| array of clients to archive | array of id/name objects  | if non-imported profiles
instances | array of instances to archive | array of id/primary_name/secondary_name objects| if non-imported profiles
objects | array of strings identifying imported objects | array of strings | if imported profiles
localdirs | pathnames for local system archiving | array of strings | if defined
types | backup types in an array, nicely formatted (first-letter capitalized) | array of strings | always
options | array of options for the job | array | always
- | append - append or overwrite the media | boolean, default true
- | purge - purge existing sets if space needed and append is true | boolean, default false
- | compress - compress archives if not already compressed | boolean, default false
- | encrypt - encrypt archives if not already encrypted | boolean, default false
- | fastseed | boolean, default false
- | deduplicate - deduplicate archives if not already dedup'ed | boolean, default false
- | email_report - include archives in email report | boolean, default false
- | retention_days - days to enforce media retention to avoid accidental override | long, default 0

## Examples

### Sample Request

```
GET /api/archive/sets/15
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response


```
{
"sets": [
    {
        "description": "",
        "status": "archive success",
        "available": true,
        "is_imported": false,
        "media_serials": "1277b774-44e3-11e4-8c71-000c29822ab1",
        "media_label": "",
        "originating_asset": "97900554-0877-4aa7-9852-471259a",
        "profile": {
            "description": "",
            "target": "Archive",
            "clients": [ ],
            "instances": [
                {
                    "id": 251,
                    "primary_name": "localhost.server.local",
                    "secondary_name": "MyFirstVM"
                },
                {
                    "id": 253,
                    "primary_name": "localhost.server.local",
                    "secondary_name": "MySecondVM"
                }
                ],
                "localdirs": [ ],
                "types": [
                    "Full"
                ],
                "options": {
                    "append": false,
                    "purge": true,
                    "compress": false,
                    "encrypt": false,
                    "dedup": false,
                    "fastseed": false,
                    "email_report": false,
                    "retention_days": 0
                },
            "start_date": "01\/29\/2015 10:30:05 am",
            "end_date": "01\/30\/2015 02:00:00 pm"
        },
        "id": 15,
        "elapsed_time": "00:00:02",
        "date": "01\/30\/2015 01:30:31 pm"
    }
],
"timestamp": 1428945404
}
```