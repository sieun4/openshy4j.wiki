# Request

## URL

| 메소드 | 경로                            | 설명                 |
| ------ | ------------------------------- | -------------------- |
| GET    | localhost:8080/cinder/:volumeId | 특정 Volume 가져오기 |

## Parameter Description

| 변수명 | 타입 | 설명 |
| ------ | ---- | ---- |
| volumeId       | String     | 볼륨ID     |

## Header

```
Content-Type: application/json
```

------

# Response

### SUCCESS

```json
{
    "id": "bc4ebc98-9de6-47e0-a2cd-843977cdd0be",
    "status": "available",
    "name": "",
    "display_name": null,
    "description": "",
    "display_description": null,
    "size": 40,
    "availability_zone": "nova",
    "created_at": "2020-09-18T02:24:59.000+00:00",
    "volume_type": "__DEFAULT__",
    "imageRef": "e5005bed-51b3-4754-849d-c94c2a46245d",
    "multiattach": false,
    "source_volid": null,
    "snapshot_id": null,
    "metadata": {},
    "bootable": true,
    "attachments": [],
    "image_id": "e5005bed-51b3-4754-849d-c94c2a46245d",
    "volume_image_metadata": {
        "signature_verified": "False",
        "image_id": "e5005bed-51b3-4754-849d-c94c2a46245d",
        "image_name": "ubuntu",
        "checksum": "0c01a8ddac9545d71187be973b037aeb",
        "container_format": "bare",
        "disk_format": "qcow2",
        "min_disk": "0",
        "min_ram": "0",
        "size": "357433344"
    },
    "os-vol-mig-status-attr:migstat": "none",
    "os-vol-tenant-attr:tenant_id": "e7153f8613d04f52a06b38a15c607cd5",
    "encrypted": false,
    "os-vol-host-attr:host": "localhost.localdomain@lvm-1#lvm-1"
}
```



