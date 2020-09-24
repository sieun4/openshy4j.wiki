# **URL**
|METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
|PUT| `/subnet/{subnetId}` |서브넷 정보 수정|



# **Parameters** 
|KEY | TYPE | DESCRIPTION |
|:---:|:---:|:---:|
|`name`|String|서브넷 이름|
|`networkId`|String|서브넷이 연결되는 네트워크 ID|
|`startIp`|String|서브넷 범위내 할당 가능한 가장 첫번째 IP|
|`endIp`|String|서브넷 범위내 할당 가능한 가장 마지막 IP|
|`gateway`|String|서브넷의 게이트웨이 IP|
|`dnsNames`|String|서브넷의 DNS Server IP|


# **Header**
```
Content-Type: application/json
```


# **Body**
```
{
    "name":"SubUpdateTest",
    "enableDHCP":true,
    "dnsNames": "8.8.4.4",
    "startIp": "10.20.30.11",
    "endIp": "10.20.30.101",
    "gateway": "10.20.30.2"
}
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
