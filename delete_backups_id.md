# (DELETE)/backups/{ids}

## Description

Delete the backup with the specified ids in a comma-separate list.  The caller must indicate if any of these backups being deleted are on legal hold.  Users will typically first call [GET /backups/related/{ids}](get_backups_related), to get any backups that are related to a backup being deleted, and getting their legal hold statuses.

## Related Resources

[GET /backups/related/{ids}](get_backups_related)

## Request

### Syntax

```
DELETE /api/backups/{ids}&legalhold={hold-ids}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Name | Description | Type | Required
--- | --- | --- | ---
{ids} | On URL, one or more backup IDs we want to delete | string | yes
- | comma-separated list of ids |
&legalhold={hold-ids} | On URL, one or more backup IDs being deleted that are legally held | string | optional
- | this will be the same or a subset of the ids specified |


## Response

The API will return a 200 status on success.


### Parameters


## Examples

### Sample Request

```
DELETE /api/backups/12561,12652&legalhold=12651
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

### Sample Response

```
200 Success
```


Failure in backup deletion will return HTTP Status 500 with a result object with an error message and KB link.
