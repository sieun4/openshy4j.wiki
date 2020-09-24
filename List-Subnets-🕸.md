# **URL**
|METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
|GET| `/subnet/` |서브넷 전체 리스트 조회|


# **Parameters** 
|KEY | TYPE | DESCRIPTION |
|:---:|:---:|:---:|
|`name`|String|서브넷 이름|
|`networkId`|String|서브넷이 연결되는 네트워크 ID|
|`startIp`|String|서브넷 범위내 할당 가능한 가장 첫번째 IP|
|`endIp`|String|서브넷 범위내 할당 가능한 가장 마지막 IP|
|`gateway`|String|서브넷의 게이트웨이 IP|
|`dnsNames`|String|서브넷의 DNS Server IP|
|`cidr`|String|서브넷 IP 대역|


# **Header**
```
Content-Type: application/json
```

# **Response: Success**

``` 
[
    {
        "id": "31629c0b-9c4e-44d6-9cc2-0d155ed2c430",
        "name": "private",
        "cidr": "100.0.0.0/24",
        "enable_dhcp": true,
        "network_id": "10bc2a45-c1d7-4d18-afac-30af185d0087",
        "tenant_id": "e7153f8613d04f52a06b38a15c607cd5",
        "dns_nameservers": [
            "8.8.8.8"
        ],
        "allocation_pools": [
            {
                "start": "100.0.0.2",
                "end": "100.0.0.254"
            }
        ],
        "host_routes": [],
        "ip_version": 4,
        "gateway_ip": "100.0.0.1",
        "ipv6_address_mode": null,
        "ipv6_ra_mode": null
    },
    {
        "id": "87876775-b609-4527-9f99-8e134284934f",
        "name": "public",
        "cidr": "192.168.0.0/24",
        "enable_dhcp": true,
        "network_id": "c13e09ea-88de-4b28-a028-5c3d8949027f",
        "tenant_id": "e7153f8613d04f52a06b38a15c607cd5",
        "dns_nameservers": [
            "8.8.8.8"
        ],
        "allocation_pools": [
            {
                "start": "192.168.0.150",
                "end": "192.168.0.190"
            }
        ],
        "host_routes": [],
        "ip_version": 4,
        "gateway_ip": "192.168.0.1",
        "ipv6_address_mode": null,
        "ipv6_ra_mode": null
    },
    {
        "id": "e8568b21-fc1a-47af-a53c-275fd402724a",
        "name": "test",
        "cidr": "20.0.0.0/24",
        "enable_dhcp": true,
        "network_id": "89337158-29a6-4dd5-81de-6f612b55c436",
        "tenant_id": "e7153f8613d04f52a06b38a15c607cd5",
        "dns_nameservers": [],
        "allocation_pools": [
            {
                "start": "20.0.0.2",
                "end": "20.0.0.254"
            }
        ],
        "host_routes": [],
        "ip_version": 4,
        "gateway_ip": "20.0.0.1",
        "ipv6_address_mode": null,
        "ipv6_ra_mode": null
    }
]
```
