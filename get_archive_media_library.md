# (GET)/archive/media/library

## Description

Returns information about the tape drive and about the slots for the tape library. This data can be used by the user to decide which tapes to load.

## Request

### Syntax

```
GET /api/archive/media/library/{device}/?sid={sid}
Host: <server host name>
Accept: application/json
AuthToken: <authentication token returned from authenticate>
```

### Parameters

{device} - media name
&sid={sid} - id of the system on which we want to return the configurable media (tape or changer).

### Response

200 success

#### Parameters

Index | Value | Type | Returned
--- | --- | --- | ---
barcodes_available| Boolean describing whether we were able to read any barcodes from this tape library. If no barcodes were found, it could mean either that there are no tapes with readable barcodes in this library or that the tape library is not capable of reading barcodes | boolean | always
drives | Associative array of drive information with the drive number as the index and ordered by drive number | array of arrays| always
slots | Associative array of slot information with the slot number as the index and ordered by slot number | array of arrays | always

drives array contains:

Index | Value | Type | Returned
--- | --- | --- | ---
index | drive number | int | always
loaded_slot | slot number of the loaded tape | int | only if loaded
barcode | barcode of loaded tape | string | only if available
status | status of the drive, 'Empty' or 'Loaded' | string| always

slots array contains:

Index | Value | Type | Returned
--- | --- | --- | ---
index | slot number | int | always
barcode | barcode of the tape for this slot | string | only if available
status | status of the slot, 'Empty' or 'Full' | string| always


### Examples

#### Sample Request

```
GET /api/archive/media/library/IBM 3573-TL changer/?sid=1
Host: <server host name>
Accept: application/json
AuthToken: 8a00sjerhterqerjlqkjlk443l4j56869h4f_)(fjdkasHHHHHkdal324
```

#### Sample Response

```

{
    "data": {
         "barcodes_available": true,
         "drives": [
              {
                  "index": 1,
                  "status": "Empty"
              },
              {
                  "index": 2,
                  "status": "Empty"
              }
         ],
         "slots": [
             {
                 "index": 1,
                 "status": "Full"
             },
             {
                 "index": 2,
                 "status": "Empty"
             },
             {
                 "index": 3,
                 "status": "Full",
                 "barcode": "000204L5"
             },
             {
                 "index": 4,
                 "status": "Full",
                 "barcode": "000201L6"
             },
             {
                 "index": 5,
                 "status": "Empty"
             },
             {
                 "index": 6,
                 "status": "Empty"
             },
             {
                 "index": 7,
                 "status": "Full",
                 "barcode": "000204L6"
             },
             {
                 "index": 8,
                 "status": "Empty"
             },
             {
                 "index": 9,
                 "status": "Full",
                 "barcode": "000205L5"
             },
             {
                 "index": 10,
                 "status": "Full",
                 "barcode": "000202L5"
             }
        ]
    },
    "timestamp": 1452633379
}

```