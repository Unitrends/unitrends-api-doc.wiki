# (put)/preferences/{username}

## Description

Modifies a user's preference

## Request

### Syntax

```
PUT api/preferences/{user}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Index | Value | Type | Required
--- | --- | --- | ---
dash_active_job_refresh | refresh rate, dashboard/active jobs widget, in seconds | string | optional
dash_alert_refresh | refresh rate, dashboard/alerts widget, in seconds | string | optional
dash_backup_refresh | refresh rate, dashboard/backups widget, in seconds | string | optional
dash_replication_refresh | refresh rate, dashboard/replication widget, in seconds | string | optional
dash_storage_refresh | refresh rate, dashboard/storage widget, in seconds | string | optional
page_jobs_refresh | refresh rate, jobs page, in seconds | string | optional
page_restore_refresh | refresh rate, restore page, in seconds | string | optional
page_protect_refresh | refresh rate, protect page, in seconds | string | optional
language | language used | string | optional
- | en - English |
- | de - Deutsch/German |
- | ja - Japanese |
show_setup_wizard | a flag to indicate if the setup wizard should be shown | string | optional
- | "true" - show the wizard after authentication  |
- | "false" - do not show the wizard after authentication |
show_help_overlay| a flag to indicate if the help overlay should be shown | string | optional
- | "true" - show the help overlay after authentication  |
- | "false" - do not show the help overlay after authentication |
show_eula| a flag to indicate if the EULA should be shown | string | optional
- | "true" - show the EULA after authentication  |
- | "false" - do not show the EULA after authentication |
dashboard_settings | user defined settings for size, position, visibility | string | optional
- | non-blank - persist size, position, visibility of widget  |
- | blank - use default |

## Response

HTTP OK (200)

### Parameters

## Examples

### Sample Request

```
PUT api/preferences
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324

{
        "dash_backup_refresh": 60
}

```

### Sample Response

```
HTTP 200 (OK) on success

HTTP 500, internal error, example:

{
  "result": [
      {
        "code": 2,
        "message": "Error saving 'dash_backup_refresh' value in database.",
        "link": "http://kb.unitrends.com/33"
      }
  ]
}
```