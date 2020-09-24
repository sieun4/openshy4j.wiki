# Request

## URL

| 메소드 | 경로              | 설명        |
| ------ | ----------------- | ----------- |
| DELETE | /volume/:volumeId | Volume 삭제 |

## Parameter Description

| 변수명   | 타입   | 설명                     |
| -------- | ------ | ------------------------ |
| volumeId | String | 삭제하고자 하는 VolumeID |

## Header

```
Content-Type: application/json
```

------

# Response

### SUCCESS

```json
"성공적으로 삭제되었습니다."
```



