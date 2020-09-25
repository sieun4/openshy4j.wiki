# Request
## URL
|메소드|경로|설명|
|----|----|----|
|GET|/api/v1/flavor/{id}/특정 Flavor 조회|

## Parameters
|변수명|타입|설명|
|----|----|----|
|id|String|flavor의 ID|

## Header
```
Content-Type: application/json
```

***
# Response
## SUCCESS
```json
{
    "id": "1",
    "name": "1",
    "ram": 1,
    "vcpus": 1,
    "disk": 1,
    "swap": 0,
    "links": [
        {
            "rel": "self",
            "href": "http://192.168.0.39:8774/v2.1/flavors/1",
            "type": null
        },
        {
            "rel": "bookmark",
            "href": "http://192.168.0.39:8774/flavors/1",
            "type": null
        }
    ],
    "OS-FLV-EXT-DATA:ephemeral": 0,
    "rxtx_factor": 1.0,
    "OS-FLV-DISABLED:disabled": false,
    "rxtx_quota": null,
    "rxtx_cap": null,
    "os-flavor-access:is_public": true
}
```