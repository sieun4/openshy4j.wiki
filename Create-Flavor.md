# Request
## URL
|메소드|경로|설명|
|----|----|----|
|POST|/api/v1/flavor/|Flavor 생성|

## Parameter Description
|변수명|타입|설명|
|----|----|----|
|name|String|Flavor 이름|
|ram|Int|ram 크기(MB)
|disk|Int|disk 크기(GB)
|vcpu|Int|vcpu 수|

## Header
```
Content-Type: application/json
```

***

# Response: Success
```json
{
    "id": "f8c5817c-23e7-42fe-8c19-013626e033ec",
    "name": "flavor10",
    "ram": 1024,
    "vcpus": 1,
    "disk": 30,
    "swap": 0,
    "links": [
        {
            "rel": "self",
            "href": "http://192.168.0.39:8774/v2.1/flavors/f8c5817c-23e7-42fe-8c19-013626e033ec",
            "type": null
        },
        {
            "rel": "bookmark",
            "href": "http://192.168.0.39:8774/flavors/f8c5817c-23e7-42fe-8c19-013626e033ec",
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