# **URL**
|METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
|GET| `/subnet/{subnetId}` |특정 서브넷 정보 조회|



# **Parameters** 
|KEY | TYPE | DESCRIPTION |
|:---:|:---:|:---:|
|`subnetId`|String|조회하고자 하는 서브넷 ID|


# **Header**
```
Content-Type: application/json
```

# **Response: Success**

``` 
{
    "id": "896c6c41-52c2-4631-be44-bc03ebcd47b8",
    "name": "testPost",
    "cidr": "10.20.30.0/24",
    "enable_dhcp": true,
    "network_id": "67330ff4-fc62-4098-9738-ddb62771ae5f",
    "tenant_id": "e7153f8613d04f52a06b38a15c607cd5",
    "dns_nameservers": [
        "8.8.4.4"
    ],
    "allocation_pools": [
        {
            "start": "10.20.30.11",
            "end": "10.20.30.101"
        }
    ],
    "host_routes": [],
    "ip_version": 4,
    "gateway_ip": "10.20.30.2",
    "ipv6_address_mode": null,
    "ipv6_ra_mode": null
}
```
