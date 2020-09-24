# Request

## URL

| 메소드 | 경로                      | 설명                         |
| ------ | ------------------------- | ---------------------------- |
| GET    | /server/console/:serverID | 해당 Server Console 접근하기 |

## Parameter Description

| 변수명   | 타입   | 설명      |
| -------- | ------ | --------- |
| serverID | String | Server ID |



## Header

```
Content-Type: application/json
```

------

# Response

### SUCCESS

```json
{
    "type": "novnc",
    "url": "http://1.220.201.107:6080/vnc_auto.html?path=%3Ftoken%3D5a78074f-c420-4ccd-897c-e2cbb9f3761b"
}
```



