# **URL**
|METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
|POST| `/subnet/create` |서브넷 생성|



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


# **Body**
```
{
    "name": "testPost",
    "networkId": "67330ff4-fc62-4098-9738-ddb62771ae5f",
    "startIp": "10.20.30.100",
    "endIp": "10.20.30.150",
    "gateway": "10.20.30.1",
    "dnsNames": "8.8.8.8",
    "cidr": "10.20.30.0/24"
}
```



# **Response: Success**

``` 
{
    "id": "bd80b5b3-be76-4494-96bb-098fdfa944fb",
    "name": "testPost",
    "cidr": "10.20.30.0/24",
    "enable_dhcp": false,
    "network_id": "67330ff4-fc62-4098-9738-ddb62771ae5f",
    "tenant_id": "e7153f8613d04f52a06b38a15c607cd5",
    "dns_nameservers": [
        "8.8.8.8"
    ],
    "allocation_pools": [
        {
            "start": "10.20.30.100",
            "end": "10.20.30.150"
        }
    ],
    "host_routes": [],
    "ip_version": 4,
    "gateway_ip": "10.20.30.1",
    "ipv6_address_mode": null,
    "ipv6_ra_mode": null
}

```
