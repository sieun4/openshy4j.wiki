# Request

## URL

| 메소드 | 경로    | 설명            |
| ------ | ------- | --------------- |
| POST   | /server | Server 생성하기 |

## Parameter Description

| 변수명    | 타입   | 설명                      |
| --------- | ------ | ------------------------- |
| name      | String | Server 이름               |
| flavorId  | String | Flavor ID                 |
| ImageId   | String | Image ID                  |
| networkId | String | Server에 부착시킬 Network |

## Header

```
Content-Type: application/json
```

------

# Response

### 생성직후 바로 Server를 반환하기 때문에 옵션 적용이 안된 값이 반환된다.

### SUCCESS

```json
{
    "id": "c7cb15b4-c177-45b2-a266-42dfcc0473c1",
    "name": null,
    "addresses": null,
    "links": [
        {
            "rel": "self",
            "href": "http://192.168.0.39:8774/v2.1/servers/c7cb15b4-c177-45b2-a266-42dfcc0473c1",
            "type": null
        },
        {
            "rel": "bookmark",
            "href": "http://192.168.0.39:8774/servers/c7cb15b4-c177-45b2-a266-42dfcc0473c1",
            "type": null
        }
    ],
    "image": null,
    "flavor": null,
    "accessIPv4": null,
    "accessIPv6": null,
    "status": null,
    "progress": 0,
    "fault": null,
    "hostId": null,
    "updated": null,
    "created": null,
    "metadata": null,
    "uuid": null,
    "adminPass": "WQ3GhWWvz8jH",
    "config_drive": null,
    "tenant_id": null,
    "user_id": null,
    "key_name": null,
    "security_groups": [
        {
            "name": "default"
        }
    ],
    "OS-EXT-STS:task_state": null,
    "OS-EXT-STS:power_state": null,
    "OS-EXT-STS:vm_state": null,
    "OS-EXT-SRV-ATTR:host": null,
    "OS-EXT-SRV-ATTR:instance_name": null,
    "OS-EXT-SRV-ATTR:hypervisor_hostname": null,
    "OS-DCF:diskConfig": "MANUAL",
    "OS-EXT-AZ:availability_zone": null,
    "OS-SRV-USG:launched_at": null,
    "OS-SRV-USG:terminated_at": null,
    "os-extended-volumes:volumes_attached": null
}
```



