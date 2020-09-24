
# **URL**
|METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
|GET| `/network/{networkId}` |특정 네트워크 정보 조회|


# **Parameters** 
|KEY | TYPE | DESCRIPTION |
|:---:|:---:|:---:|
|`networkId`|String|네트워크 ID|


# **Header**
```
Content-Type: application/json
```

# **Response: Success**
```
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
}
```