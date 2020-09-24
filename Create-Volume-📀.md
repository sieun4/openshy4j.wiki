# Request

## URL

| 메소드 | 경로                  | 설명            |
| ------ | --------------------- | --------------- |
| POST   | localhost:8080/volume | Volume 생성하기 |

## Parameter Description

| 변수명      | 타입   | 설명        |
| ----------- | ------ | ----------- |
| name        | String | Volume 이름 |
| description | String | Volume 설명 |
| size        | Int    | Volume 크기 |

## Header

```
Content-Type: application/json
```

------

# Response

### SUCCESS

```json
{
    "id": "dabaf73d-727e-4148-9cf2-9cdc769338b8",
    "status": "creating",
    "name": "test_volume",
    "display_name": null,
    "description": "test_description",
    "display_description": null,
    "size": 10,
    "availability_zone": "nova",
    "created_at": "2020-09-24T06:28:44.000+00:00",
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



