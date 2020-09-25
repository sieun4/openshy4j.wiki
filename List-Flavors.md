# Request
## URL
|METHOD|PATH|DESCRIPTION| 
|-------|-------|-------|
|GET|/flavor/|Flavor 리스트 조회|

## Header
```
Content-Type: application/json
```

***

# Response
## SUCCESS
```json
[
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
    },
    {
        "id": "10186986-78f8-428e-b1b6-dcf9297a655b",
        "name": "1-1-20",
        "ram": 1024,
        "vcpus": 1,
        "disk": 20,
        "swap": 0,
        "links": [
            {
                "rel": "self",
                "href": "http://192.168.0.39:8774/v2.1/flavors/10186986-78f8-428e-b1b6-dcf9297a655b",
                "type": null
            },
            {
                "rel": "bookmark",
                "href": "http://192.168.0.39:8774/flavors/10186986-78f8-428e-b1b6-dcf9297a655b",
                "type": null
            }
        ],
        "OS-FLV-EXT-DATA:ephemeral": 0,
        "rxtx_factor": 1.0,
        "OS-FLV-DISABLED:disabled": false,
        "rxtx_quota": null,
        "rxtx_cap": null,
        "os-flavor-access:is_public": true
    },
    {
        "id": "47813d3f-3359-4641-b145-11a1724b5e40",
        "name": "flavor3",
        "ram": 1024,
        "vcpus": 1,
        "disk": 10,
        "swap": 0,
        "links": [
            {
                "rel": "self",
                "href": "http://192.168.0.39:8774/v2.1/flavors/47813d3f-3359-4641-b145-11a1724b5e40",
                "type": null
            },
            {
                "rel": "bookmark",
                "href": "http://192.168.0.39:8774/flavors/47813d3f-3359-4641-b145-11a1724b5e40",
                "type": null
            }
        ],
        "OS-FLV-EXT-DATA:ephemeral": 0,
        "rxtx_factor": 1.0,
        "OS-FLV-DISABLED:disabled": false,
        "rxtx_quota": null,
        "rxtx_cap": null,
        "os-flavor-access:is_public": true
    },
    {
        "id": "d84a2ab5-23b6-4544-873e-4e142b372423",
        "name": "2-3-30",
        "ram": 3072,
        "vcpus": 2,
        "disk": 30,
        "swap": 0,
        "links": [
            {
                "rel": "self",
                "href": "http://192.168.0.39:8774/v2.1/flavors/d84a2ab5-23b6-4544-873e-4e142b372423",
                "type": null
            },
            {
                "rel": "bookmark",
                "href": "http://192.168.0.39:8774/flavors/d84a2ab5-23b6-4544-873e-4e142b372423",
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
]

```


