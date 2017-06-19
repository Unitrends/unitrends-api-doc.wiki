# (GET)/inventory/status

## Description

Get the inventory backup protection status for the environment or for the children of specified node id.  The information that comes back is not a tree structure, i.e., it is a flat list of items protected with their recent protection status and any schedule protecting it.  

## Request

### Syntax

```
GET /api/inventory/status/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

Optional filters include:

Filter | Description | Example
---- | ---- | ----
?sid={sid} | return only the status of the current system | GET /inventory/status/?sid=1
?grandclient={1 or 0} | return only copied assets (replicated grandclients) (1) or return only directly attached assets | GET /inventory/?grandclient=1
- | default is 0 (directly attached clients) |


### Response

200 success

#### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
id | node ID | int | always
name | node name | string | always
type_family | the "family" that the node type belongs to | int | always
- | see [GET /inventory](get_inventory) for type_family type list | |
type | node type | int | always
- | see [GET /inventory](get_inventory) for type list | |
last_backups | summary of each of the last {days} (default 7) days of backups | array | always if grandclient=0 (empty array if none), never is granclient=1
last_backup_copies | summary of each of the last {days} days of backup copies | array | always, empty array if none

The _last_backups_ array is a summary array, with one cell for each day, as follows:


Index | Value | Type | Returned
--- | --- | --- | ---
day | which day of week, from 0 (Sunday) to 6 (Saturday) | int | always
successes | array with the count of the number of successes for this day and the corresponding backup ids | array | always
warnings | array with the count of the number of warnings for this day and the corresponding backup ids | array | always
failures | array with the count of the number of failures for this day and the corresponding backup ids | array | always
incomplete | array with the count of the number of incomplete backups for this day and the corresponding backup ids | array | always

The _last_backup_copies_ array is a summary array with one cell per day and each target as a sub-array for that day, as follows:

Index | Value | Type | Returned
--- | --- | --- | ---
day | which day of week, from 0 (Sunday) to 6 (Saturday) | int | always
successes | array with the count of the number of backup copy successes for this day and the corresponding backup copy ids (archive ids have an a behind them) | array | always if grandclient=0 (may be empty), never is granclient=1
failures | array with the count of the number of backup copy failures for this day and the corresponding backup copy
incomplete | array with the count of the number of incomplete backup copies for this day and the corresponding backup copy ids | array | always 
backup_copy_targets | sub-array of target information for the day with the target name as the key | array | always if grandclient=0 (may be empty), never is granclient=1
- | successes - array with the count of the number of backup copy successes for this day and the corresponding backup copy ids | array | always if grandclient=0 (may be empty), never is granclient=1
- | failures - array with the count of the number of backup copy failures for this day and the corresponding backup copy ids | array | always if grandclient=0 (may be empty), never is granclient=1
- | incomplete - array with the count of the number of incomplete backup copy for this day and the corresponding backup copy ids | array | always if grandclient=0 (may be empty), never is granclient=1


### Examples

#### Sample Request

```
GET /api/inventory/status/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

GET /inventory/status/

```
{
  "inventory": [
    {
      "type_family": 2000,
      "id": "3_4_1_8",
      "name": "devpc601",
      "type": 2015,
      "last_backups": [
        {
          "day": 0,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        },
        {
          "day": 1,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        },
        {
          "day": 2,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        },
        {
          "day": 3,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        },
        {
          "day": 4,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        },
        {
          "day": 5,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        },
        {
          "day": 6,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        }
      ],
      "last_backup_copies": [
        {
          "day": 0,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": []
        },
        {
          "day": 1,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": []
        },
        {
          "day": 2,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": []
        },
        {
          "day": 3,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": []
        },
        {
          "day": 4,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": []
        },
        {
          "day": 5,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": []
        },
        {
          "day": 6,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": []
        }
      ]
    },
    {
      "type_family": 104000,
      "id": "3_4_100_20",
      "name": "oracledb",
      "type": 104002,
      "last_backups": [
        {
          "day": 0,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        },
        {
          "day": 1,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        },
        {
          "day": 2,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        },
        {
          "day": 3,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        },
        {
          "day": 4,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        },
        {
          "day": 5,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        },
        {
          "day": 6,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        }
      ],
      "last_backup_copies": [
        {
          "day": 0,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": []
        },
        {
          "day": 1,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": []
        },
        {
          "day": 2,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": []
        },
        {
          "day": 3,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": []
        },
        {
          "day": 4,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": []
        },
        {
          "day": 5,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": []
        },
        {
          "day": 6,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": []
        }
      ]
    },
    {
      "type_family": 202000,
      "id": "3_5_40_49434d53-0200-909a-2500-9a902500e3ce_265",
      "name": "AwakeOrAsleep?1MB",
      "type": 202009,
      "last_backups": [
        {
          "day": 0,
          "successes": {
            "count": 291,
            "ids": [
              143628,
              143631,
(too many to show)
              144721,
              144725,
              144728,
              144732,
              144736
            ]
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        },
        {
          "day": 1,
          "successes": {
            "count": 296,
            "ids": [
              144740,
              144744,
              144749,
(too many to show)
              145862,
              145865,
              145869,
              145872,
              145876
            ]
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        },
        {
          "day": 2,
          "successes": {
            "count": 297,
            "ids": [
              145879,
              145884,
              145889,
(too many to show)
              146993,
              146996,
              146999
            ]
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        },
        {
          "day": 3,
          "successes": {
            "count": 281,
            "ids": [
              147073,
              147075,
              147078,
(too many to show)
              147067,
              147070
            ]
          },
          "failures": {
            "count": 3,
            "ids": [
              147492,
              147667,
              147879
            ]
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        },
        {
          "day": 4,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 1,
            "ids": [
              147890
            ]
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 1,
            "ids": [
              147905
            ]
          }
        },
        {
          "day": 5,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        },
        {
          "day": 6,
          "successes": {
            "count": 314,
            "ids": [
              142492,
              142495,
(too many to show)
              142484,
              142488
            ]
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        }
      ],
      "last_backup_copies": [
        {
          "day": 0,
          "successes": {
            "count": 289,
            "ids": [
              143628,
              143635,
              143639,
(too many to show)
              144725,
              144728,
              144732
            ]
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": {
            "REST_API_UEB": {
              "successes": {
                "count": 289,
                "ids": [
                  143628,
                  143635,
(too many to show)
                  144725,
                  144728,
                  144732
                ]
              },
              "failures": {
                "count": 0,
                "ids": []
              },
              "incomplete": {
                "count": 0,
                "ids": []
              }
            }
          }
        },
        {
          "day": 1,
          "successes": {
            "count": 296,
            "ids": [
              144736,
              144740,
(too many to show)
              145865,
              145869,
              145872
            ]
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": {
            "REST_API_UEB": {
              "successes": {
                "count": 296,
                "ids": [
                  144736,
(too many to show)
                  145862,
                  145865,
                  145869,
                  145872
                ]
              },
              "failures": {
                "count": 0,
                "ids": []
              },
              "incomplete": {
                "count": 0,
                "ids": []
              }
            }
          }
        },
        {
          "day": 2,
          "successes": {
            "count": 297,
            "ids": [
              145876,
              145879,
              145884,
              145889,
              145892,
(too many to show)
              146984,
              146987,
              146990,
              146993,
              146996
            ]
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": {
            "REST_API_UEB": {
              "successes": {
                "count": 297,
                "ids": [
                  145876,
                  145879,
                  145884,
                  145889,
                  145892,
                  145896,
                  145900,
                  145904,
                  145908,
                  145911,
(too many to show)
                  146987,
                  146990,
                  146993,
                  146996
                ]
              },
              "failures": {
                "count": 0,
                "ids": []
              },
              "incomplete": {
                "count": 0,
                "ids": []
              }
            }
          }
        },
        {
          "day": 3,
          "successes": {
            "count": 283,
            "ids": [
              146999,
              147002,
              147005,
              147007,
              147011,
              147014,
(too many to show)
              147858,
              147861,
              147864,
              147867,
              147870,
              147873,
              147876
            ]
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": {
            "REST_API_UEB": {
              "successes": {
                "count": 283,
                "ids": [
                  146999,
                  147002,
                  147005,
                  147007,
(too many to show)
                  147864,
                  147867,
                  147870,
                  147873,
                  147876
                ]
              },
              "failures": {
                "count": 0,
                "ids": []
              },
              "incomplete": {
                "count": 0,
                "ids": []
              }
            }
          }
        },
        {
          "day": 4,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": []
        },
        {
          "day": 5,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": []
        },
        {
          "day": 6,
          "successes": {
            "count": 313,
            "ids": [
              142427,
              142431,
              142436,
              142439,
              142443,
              142447,
(too many to show)
              143608,
              143612,
              143615,
              143619,
              143623
            ]
          },
          "failures": {
            "count": 1,
            "ids": [
              143577
            ]
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": {
            "REST_API_UEB": {
              "successes": {
                "count": 313,
                "ids": [
                  142427,
                  142431,
                  142436,
                  142439,
                  142443,
(too many to show)
                  143612,
                  143615,
                  143619,
                  143623
                ]
              },
              "failures": {
                "count": 1,
                "ids": [
                  143577
                ]
              },
              "incomplete": {
                "count": 0,
                "ids": []
              }
            }
          }
        }
      ]
    },
(too many to show)
    {
      "type_family": 104000,
      "id": "1_55_101_501",
      "name": "oracledb12c",
      "type": 104002,
      "last_backups": [
        {
          "day": 0,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        },
        {
          "day": 1,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        },
        {
          "day": 2,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        },
        {
          "day": 3,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        },
        {
          "day": 4,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        },
        {
          "day": 5,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        },
        {
          "day": 6,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "warnings": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          }
        }
      ],
      "last_backup_copies": [
        {
          "day": 0,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": []
        },
        {
          "day": 1,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": []
        },
        {
          "day": 2,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": []
        },
        {
          "day": 3,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": []
        },
        {
          "day": 4,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": []
        },
        {
          "day": 5,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": []
        },
        {
          "day": 6,
          "successes": {
            "count": 0,
            "ids": []
          },
          "failures": {
            "count": 0,
            "ids": []
          },
          "incomplete": {
            "count": 0,
            "ids": []
          },
          "backup_copy_targets": []
        }
      ]
    }
  ],
  "timestamp": 1441919044
}


```
