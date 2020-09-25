# Request
## URL
|METHOD|PATH|DESCRIPTION| 
|-------|-------|-------|
|Get|/api/v1/floating-ip/|Floating IP 리스트 조회|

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
        "id": "0d63c245-e47a-4a91-978a-e7df24f424fe",
        "instance_id": null,
        "ip": "192.168.0.187",
        "fixed_ip": null,
        "pool": "public"
    },
    {
        "id": "25442a3d-a6ff-45dc-b569-628124d65f99",
        "instance_id": "5a7c92e7-c6c3-494b-9d11-0bea87ad1a25",
        "ip": "192.168.0.175",
        "fixed_ip": "100.0.0.74",
        "pool": "public"
    },
    {
        "id": "6b4140f1-9ca4-4919-ab1d-221913a56dc1",
        "instance_id": "45ebd108-bac8-428d-afd4-0a67e7823834",
        "ip": "192.168.0.186",
        "fixed_ip": "100.0.0.15",
        "pool": "public"
    },
    {
        "id": "857603e8-fbec-47e7-8f94-6814887c1490",
        "instance_id": null,
        "ip": "192.168.0.156",
        "fixed_ip": null,
        "pool": "public"
    },
    {
        "id": "a8b6d57e-e9c1-488e-ac45-b26b45d07e98",
        "instance_id": null,
        "ip": "192.168.0.155",
        "fixed_ip": null,
        "pool": "public"
    },
    {
        "id": "bcf7bb08-5e46-49c7-b8cf-d520751875f5",
        "instance_id": null,
        "ip": "192.168.0.151",
        "fixed_ip": null,
        "pool": "public"
    },
    {
        "id": "bdec3413-b253-4c9d-9568-c02643a3edf7",
        "instance_id": "e62bb40d-5b5c-4e60-a8d1-86c1f69f64e0",
        "ip": "192.168.0.178",
        "fixed_ip": "100.0.0.12",
        "pool": "public"
    },
    {
        "id": "c499385b-6182-4b40-9555-e464722e645d",
        "instance_id": null,
        "ip": "192.168.0.153",
        "fixed_ip": null,
        "pool": "public"
    },
    {
        "id": "c6faa545-f212-4db3-b03a-be77e3f1a468",
        "instance_id": null,
        "ip": "192.168.0.180",
        "fixed_ip": null,
        "pool": "public"
    }
]
```