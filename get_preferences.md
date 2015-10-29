# (GET)/preferences/{username}

## Description

Get preferences.  If a username is provided, the user-specific preferences are returned.  If no user is specified, any system-wide preferences are returned.

## Request

### Syntax

```
GET /api/preferences/
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters


## Response

200 success

### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
dash_active_job_refresh | refresh rate, dashboard/active jobs widget, in seconds | string | always
dash_alert_refresh | refresh rate, dashboard/alerts widget, in seconds | string | always
dash_backup_refresh | refresh rate, dashboard/backups widget, in seconds | string | always
dash_replication_refresh | refresh rate, dashboard/replication widget, in seconds | string | always
dash_storage_refresh | refresh rate, dashboard/storage widget, in seconds | string | always
page_jobs_refresh | refresh rate, jobs page, in seconds | string | always
page_restore_refresh | refresh rate, restore page, in seconds | string | always
page_protect_refresh | refresh rate, protect page, in seconds | string | always
language | language used | string | always
- | en - English |
- | de - Deutsch/German |
- | ja - Japanese |
show_setup_wizard | a flag to indicate if the setup wizard should be shown | string | always
- | "true" - show the wizard after authentication  |
- | "false" - do not show the wizard after authentication |
show_help_overlay| a flag to indicate if the help overlay should be shown | string | always
- | "true" - show the help overlay after authentication  |
- | "false" - do not show the help overlay after authentication |
show_eula| a flag to indicate if the EULA should be shown | string | always
- | "true" - show the EULA after authentication  |
- | "false" - do not show the EULA after authentication |
dashboard_settings | user defined settings for size, position, visibility | string | always
- | non-blank - persist size, position, visibility of widget  |
- | blank - use default |

## Examples

### Sample Request

```
GET /api/preferences/root/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response
```
{
    "data": [
        {
            "dash_active_job_refresh": "10",
            "dash_alert_refresh": "10",
            "dash_backup_refresh": "0",
            "dash_replication_refresh": "0",
            "dash_restore_refresh": "0",
            "dash_storage_refresh": "10",
            "page_jobs_refresh": "10",
            "page_protect_refresh": "10",
            "page_restore_refresh": "10",
            "language": "en",
            "show_setup_wizard": "false",
            "show_help_overlay": "true",
            "show_eula": "true",
            "dashboard_settings": ""
        }
    ],
    "timestamp": 1422022078
}

```

### Sample Request for one parameter

```
GET /api/preferences/root/dash_backup_refresh/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response
```
{
        "dash_backup_refresh": 10
}

```