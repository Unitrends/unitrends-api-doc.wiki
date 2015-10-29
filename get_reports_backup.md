# (GET)/reports/backup _or_   (GET)/reports/backup/list

## Description

Get the list of backup reports and run the specified report by name.  The report list API important metadata about each report, including its name (used to construct the URL to run the report) a title and description for UI display, and the names of columns, along with a formatted column name.

## Request

### Syntax

```
GET /api/reports/list/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
sid={system ID} |  Run reports for the specified system only | /api/reports/backup/protection?sid=1
start_date={date} | Return report information starting on specified date | /api/reports/backup/protection?start_date=08/30/2014
end_date={date} | Return report information ending on specified date | /api/reports/backup/protection?end_date=09/20/2014
order | order report data by date newest first (desc), the default or ascending (asc)
format | return data as a table of JSON objects (raw), a csv-file (csv) or a pdf
start_row | return data starting with item start_row (1 by default)
count | return a maximum of count rows of data by default (1000)

### Response

200 success

### Methods

Using the list API, information about the available reports is returned.  The name of the report is then used to construct the URL to run each report, as follows:

[(GET)/reports/backup/protection_summary](get_reports_summary)

[(GET)/reports/backup/history](get_reports_backup_history)

[(GET)/reports/backup/legal_hold](get_reports_backup_history)

### Examples

#### Sample Request

```
GET /api/reports/backup/list/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```

{
    "reports": [
        {
            "backup": [
                {
                    "name": "protection_summary",
                    "title": "Protection Summary",
                    "desc": "A summary of protection details and lists of all protected and unprotected instances within the selected date range.",
                    "cols": [
                        {
                        "summary": [
                            { "system_name" : "string" },
                            { "client_name" : "string" },
                            { "app_name" : "string" },
                            { "instance_name" : "string" },
                            { "database__name" : "string" },
                            { "last_backup_date": "string" },
                            { "last_replication_date" : "string" },
                            { "last_archive_date" : "string" }
                        ],
                        "backup": [
                            { "system_name" : "string" },
                            { "client_name" : "string" },
                            { "app_name" : "string" },
                            { "instance_name" : "string" },
                            { "database__name" : "string" },
                            { "last_backup_date": "string" },
                            { "job_name": "string" },
                            { "type": "string" },
                            { "count": "long" }
                        ],
                        "replication": [
                            { "system_name" : "string" },
                            { "client_name" : "string" },
                            { "app_name" : "string" },
                            { "instance_name" : "string" },
                            { "database__name" : "string" },
                            { "last_replication_date": "string" },
                            { "job_name": "string" },
                            { "type": "string" },
                            { "count": "long" }
                        ],
                        "archive": [
                            { "system_name" : "string" },
                            { "client_name" : "string" },
                            { "app_name" : "string" },
                            { "instance_name" : "string" },
                            { "database__name" : "string" },
                            { "last_archive_date": "string" },
                            { "job_name": "string" },
                            { "type": "string" },
                            { "count": "long" }
                        ],
                        "unprotected": [
                            { "system_name": "string" },
                            { "client_name" : "string" },
                            { "app_name" : "string" },
                            { "instance_name" : "string" },
                            { "database__name" : "string" }
                        ]
                        }
                    ],
                    "extra_cols": []
                },
                {
                    "name": "history",
                    "title": "Backup History",
                    "desc": "Backups within the specified date range.",
                    "cols": [
                        { "client_name": "string" },
                        { "system_name" : "string" },
                        { "app_name" : "string" },
                        { "instance_name" : "string" },
                        { "database_name" : "string" },
                        { "id": "long" },
                        { "files" : "long" },
                        { "complete": "boolean" },
                        { "status": "string" },
                        { "replication_status": "string" },
                        { "verify_status": "string" },
                        { "certify_status": "string" },
                        { "encrypted" : "boolean" },
                        { "start_date" : "string" },
                        { "end_date" : "string" },
                        { "elapsed_time" : "string" },
                        { "type": "string" },
                        { "size" : "long" }
                    ],
                    "extra_cols": []
                },
                {
                    "name": "legal_hold",
                    "title": "Legal Hold",
                    "desc": "Backups that are currently on legal hold.",
                    "cols": [
                        { "client_name": "string" },
                        { "system_name" : "string" },
                        { "app_name" : "string" },
                        { "instance_name" : "string" },
                        { "database_name" : "string" },
                        { "id": "long" },
                        { "start_date" : "string" },
                        { "hold_end_date" : "string" },
                        { "hold_days": "long" },
                        { "type": "string" },
                        { "size" : "long" }
                    ],
                    "extra_cols": []
                }
            ]
        }
    ]
}



```
