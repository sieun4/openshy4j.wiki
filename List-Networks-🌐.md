# **URL**
|METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
|GET| `/network` | 네트워크 리스트 조회|


# **Parameters** 
|KEY | TYPE | DESCRIPTION |
|:---:|:---:|:---:|
|`name`|String|네트워크 이름|
|`networkType`|NetworkType|네트워크 타입|
|`externalRouter`|boolean|외부 네트워크 연결 여부|
|`shared`|boolean|네트워크 공유 여부|


# **Response: Success**
```
{
    [
    {
        "status": "ACTIVE",
        "subnets": [
            "31629c0b-9c4e-44d6-9cc2-0d155ed2c430"
        ],
        "neutronSubnets": [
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
            }
        ],
        "name": "private",
        "id": "10bc2a45-c1d7-4d18-afac-30af185d0087",
        "shared": true,
        "provider:physical_network": null,
        "admin_state_up": true,
        "tenant_id": "e7153f8613d04f52a06b38a15c607cd5",
        "provider:network_type": "vxlan",
        "router:external": false,
        "provider:segmentation_id": "1",
        "availability_zone_hints": [],
        "availability_zones": [
            "nova"
        ],
        "mtu": 1450
    },
    {
        "status": "ACTIVE",
        "subnets": [],
        "neutronSubnets": null,
        "name": "testCreateNet",
        "id": "9f3c7925-86b1-4deb-9ab5-cebf2fdfce3a",
        "shared": true,
        "provider:physical_network": null,
        "admin_state_up": true,
        "tenant_id": "e7153f8613d04f52a06b38a15c607cd5",
        "provider:network_type": "vxlan",
        "router:external": false,
        "provider:segmentation_id": "3",
        "availability_zone_hints": [],
        "availability_zones": [],
        "mtu": 1450
    },
    {
        "status": "ACTIVE",
        "subnets": [
            "87876775-b609-4527-9f99-8e134284934f"
        ],
        "neutronSubnets": [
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
            }
        ],
        "name": "public",
        "id": "c13e09ea-88de-4b28-a028-5c3d8949027f",
        "shared": true,
        "provider:physical_network": "physnet1",
        "admin_state_up": true,
        "tenant_id": "e7153f8613d04f52a06b38a15c607cd5",
        "provider:network_type": "flat",
        "router:external": true,
        "provider:segmentation_id": null,
        "availability_zone_hints": [],
        "availability_zones": [
            "nova"
        ],
        "mtu": 1500
    }
]
}

```
