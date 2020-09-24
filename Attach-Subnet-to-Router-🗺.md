# Request

## URL

| 메소드 | 경로                           | 설명            |
| ------ | ------------------------------ | --------------- |
| POST   | /router/:routerID/attachsubnet | Router 수정하기 |

## Parameter Description

| 변수명   | 타입   | 설명             |
| -------- | ------ | ---------------- |
| routerID | String | Router ID        |
| subnetID | String | 부착할 Subnet ID |

## Header

```
Content-Type: application/json
```

------

# Response

### SUCCESS

```json
{
    "id": "fe75e6db-2eb5-4bf4-a896-5ed7daac54bd",
    "tenant_id": "e7153f8613d04f52a06b38a15c607cd5",
    "subnet_id": "e8568b21-fc1a-47af-a53c-275fd402724a",
    "port_id": "26836eda-70e6-446c-a778-1dec03262d21"
}
```



