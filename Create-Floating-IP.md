# Request
## URL
|메소드|경로|설명|
|----|----|----|
|POST|/api/v1/floating-ip/{pool}|Floating IP 할당|

## Parameter Description
|변수명|타입|설명|
|pool|String|IP를 할당할 pool|

## Header
```
Content-Type: application/json
```

***

# Response: Success
```json
{
    "id": "02cfc6c0-9ce8-48e6-9249-9b2633431fc9",
    "instance_id": null,
    "ip": "192.168.0.190",
    "fixed_ip": null,
    "pool": "public"
}
```