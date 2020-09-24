# **URL**
|METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
|POST| `/network/create` | 네트워크 생성|



# **Parameters** 
|KEY | TYPE | DESCRIPTION |
|:---:|:---:|:---:|
|`name`|String|네트워크 이름|
|`networkType`|NetworkType|네트워크 타입|
|`externalRouter`|boolean|외부 네트워크 연결 여부|
|`shared`|boolean|네트워크 공유 여부|


# **Header**
```
Content-Type: application/json
```


# **Body**

``` 
{
  "name": "testCreateNet",
  "networkType": "vxlan",
  "externalRouter": false,
  "shared": true
} 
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
