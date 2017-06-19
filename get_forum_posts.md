# (GET)/forum/posts

#(GET)/forum/posts/{ueb|ce}

## Description

Get forum post information for either Unitrends Free (ce, the default) or the UEB/RS appliance family.

## Request

### Syntax

```
GET /api/forum/posts/{ce|ueb}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>}
```

### Parameters

The following parameters may be specified on the URL to filter the user information returned.


Name | Description | Required
--- | --- | 
count | limit the number of posts returned (default is 5) | No
type | either likes or date to order by most liked or date (default is date) | No
forum | either ueb or ce to get posts from that forum (default is ce) | No
?sid={sid} | The system ID for the system for which we want to get forum user info | No


### Response


#### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
Id| user ID | string | always
CommentCount | number of comments on the post | int | always
Date | nicely formatted date of the post | string | always
Likes | number of times the posts was liked | int | always
Link | link to the forum itself for this post | string | always
Message | the post itself | string | always
Title | the title of the post | string | always
User | the author of the post | string | always



### Examples

#### Sample Request

```
GET /api/forum/posts/ce
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response


```
{
  "posts": [
        {
            "CommentCount": 1,
            "Date": "2015-11-12T14:45:43",
            "Id": "0D54000002lUBoQCAW",
            "Likes": 0,
            "Link": "https://unitrends-support.force.com/UnitrendsFree/s/question/0D54000002lUBoQCAW",
            "Message": "I am running the latest version (8.2) - on one of my servers, the SQL instance for SharePoint 2010 is showing up fine - on another ser
ver - it is not.  I know it worked fine in the past, as I have an active SQL backup running that I had previous setup.  The problem now, is that I can't edit
it, as I do not see it in the navigation under the appropriate server.  The SharePoint instance is present, but not SQL - any thoughts?",
            "Title": "SQL 2008 missing from Sharepoint server",
            "User": "fred"
        },
        {
            "CommentCount": 0,
            "Date": "2015-11-10T15:49:27",
            "Id": "0D54000002mcLwXCAU",
            "Likes": 0,
            "Link": "https://unitrends-support.force.com/UnitrendsFree/s/question/0D54000002mcLwXCAU",
            "Message": "Hello\nIs it possible to upgrade the storage of .my UVB backup architecture to the new UEB 9 ? because i am not very rich in Terabytes
...\nThanks",
            "Title": "UVB 8 to UEB 9 upgrade",
            "User": "chico"
        }
    ],
    "timestamp": 1447382266
}


```
