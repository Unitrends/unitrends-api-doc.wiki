# (GET)/archive/media/sets

## Description

Returns the list of archive sets that exist on the specified media.  The user then can decide if the catalogs should be imported or not.

## Request

### Syntax

```
GET /api/archive/media/sets/{media}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

/sid={sid} - id of the system on which we want to return the media sets.

&slots={comma-separated slot list} - if a changer, a list of all slots to check, or "all", or "none".

### Response

200 success

#### Parameters

On successful execution, the list of sets on the specified media.  Each set is defined as follows:

Index | Value | Type | Returned
--- | --- | --- | ---
description | description about the set | string | always
date | formatted date of archive set | string | always
needs_import | true if the user needs to import the set into the archive catalog | boolean | always
- | false if the set is already imported |

### Examples

#### Sample Request

```
GET /api/archive/media/sets/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```

{
            "sets": [
                 {
                     "date": "09/19/2014   03:13:07AM",
                     "description": "Archive Schedule 'lmc test'",
                     "needs_import": true
               },
               {
                     "date": "09/20/2014   03:13:07AM",
                     "description": "Archive Schedule 'lmc test'",
                     "needs_import": true
               }

}

```
