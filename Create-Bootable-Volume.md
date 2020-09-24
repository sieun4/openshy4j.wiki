# Request

## URL

| 메소드 | 경로         | 설명                     |
| ------ | ------------ | ------------------------ |
| POST   | /volume/boot | Bootable Volume 생성하기 |

## Parameter Description

| 변수명      | 타입   | 설명                   |
| ----------- | ------ | ---------------------- |
| name        | String | Bootable Volume 이름   |
| description | String | Bootable Volume 설명   |
| size        | Int    | Bootable Volume 크기   |
| imageID     | String | Bootable Volume 이미지 |

## Header

```
Content-Type: application/json
```

------

# Response

### SUCCESS

```json
{
    "id": "e1ced841-2953-45e1-a5a7-4a008d0305df",
    "status": "creating",
    "name": "test-bootVolume",
    "display_name": null,
    "description": "testdes",
    "display_description": null,
    "size": 10,
    "availability_zone": "nova",
    "created_at": "2020-09-24T06:38:03.000+00:00",
    "volume_type": "__DEFAULT__",
    "imageRef": null,
    "multiattach": false,
    "source_volid": null,
    "snapshot_id": null,
    "metadata": {},
    "bootable": false,
    "attachments": [],
    "image_id": null,
    "volume_image_metadata": null,
    "os-vol-mig-status-attr:migstat": "none",
    "os-vol-tenant-attr:tenant_id": null,
    "encrypted": false,
    "os-vol-host-attr:host": null
}
```



