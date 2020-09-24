# Request

## URL

| 메소드 | 경로    | 설명                 |
| ------ | ------- | -------------------- |
| POST   | /router | 특정 Router 가져오기 |

## Parameter Description

| 변수명 | 타입   | 설명        |
| ------ | ------ | ----------- |
| name   | String | Router 이름 |

## Header

```
Content-Type: application/json
```

------

# Response

### SUCCESS

```json
{
    "id": "67a7d1ea-4c89-4e08-9e5e-aaa8109b3e13",
    "name": "routertesddddddt",
    "status": "ACTIVE",
    "external_gateway_info": null,
    "admin_state_up": true,
    "tenant_id": "e7153f8613d04f52a06b38a15c607cd5",
    "routes": [],
    "distributed": false
}
```



