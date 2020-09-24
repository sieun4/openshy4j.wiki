# Request

## URL

| 메소드 | 경로               | 설명                 |
| ------ | ------------------ | -------------------- |
| GET    | /routers/:routerID | 특정 Router 가져오기 |

## Parameter Description

| 변수명   | 타입   | 설명     |
| -------- | ------ | -------- |
| routerID | String | RouterId |

## Header

```
Content-Type: application/json
```

------

# Response

### SUCCESS

```json
{
    "id": "ba56d9f4-33e2-44c2-90f0-eb25fbb35ebe",
    "name": "router",
    "status": "ACTIVE",
    "external_gateway_info": {
        "network_id": "c13e09ea-88de-4b28-a028-5c3d8949027f",
        "enable_snat": true
    },
    "admin_state_up": true,
    "tenant_id": "e7153f8613d04f52a06b38a15c607cd5",
    "routes": [],
    "distributed": false
}
```



