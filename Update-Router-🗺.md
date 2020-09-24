# Request

## URL

| 메소드 | 경로              | 설명            |
| ------ | ----------------- | --------------- |
| PUT    | /router/:routerID | Router 수정하기 |

## Parameter Description

| 변수명   | 타입   | 설명        |
| -------- | ------ | ----------- |
| routerID | String | Router ID   |
| name     | String | 변경할 이름 |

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
    "name": "change",
    "status": "ACTIVE",
    "external_gateway_info": null,
    "admin_state_up": true,
    "tenant_id": "e7153f8613d04f52a06b38a15c607cd5",
    "routes": [],
    "distributed": false
}
```



