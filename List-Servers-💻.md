# Request

## URL

| 메소드 | 경로     | 설명          |
| ------ | -------- | ------------- |
| GET    | /servers | Server 리스트 |

## Parameter Description

| 변수명 | 타입 | 설명 |
| ------ | ---- | ---- |
|        |      |      |

## Header

```
Content-Type: application/json
```

------

# Response

### SUCCESS

```json
[
    {
        "id": "da8294bb-5068-41d5-ae11-9e43aa072dc8",
        "name": "testServer",
        "addresses": {
            "addresses": {
                "test": [
                    {
                        "version": 4,
                        "addr": "20.0.0.135",
                        "OS-EXT-IPS-MAC:mac_addr": "fa:16:3e:86:1a:b1",
                        "OS-EXT-IPS:type": "fixed"
                    }
                ]
            }
        },
        "links": [
            {
                "rel": "self",
                "href": "http://192.168.0.39:8774/v2.1/servers/da8294bb-5068-41d5-ae11-9e43aa072dc8",
                "type": null
            },
            {
                "rel": "bookmark",
                "href": "http://192.168.0.39:8774/servers/da8294bb-5068-41d5-ae11-9e43aa072dc8",
                "type": null
            }
        ],
        "image": {
            "id": "fc82ac33-899f-4afb-a250-1d1fc099fdc0",
            "status": "ACTIVE",
            "name": "CentOS-7.8",
            "progress": 100,
            "minRam": 0,
            "minDisk": 0,
            "created": "2020-09-16T02:52:13.000+00:00",
            "updated": "2020-09-16T02:52:18.000+00:00",
            "links": [
                {
                    "rel": "self",
                    "href": "http://192.168.0.39:8774/v2.1/images/fc82ac33-899f-4afb-a250-1d1fc099fdc0",
                    "type": null
                },
                {
                    "rel": "bookmark",
                    "href": "http://192.168.0.39:8774/images/fc82ac33-899f-4afb-a250-1d1fc099fdc0",
                    "type": null
                },
                {
                    "rel": "alternate",
                    "href": "http://172.16.0.250:9292/images/fc82ac33-899f-4afb-a250-1d1fc099fdc0",
                    "type": "application/vnd.openstack.image"
                }
            ],
            "metaData": {},
            "OS-EXT-IMG-SIZE:size": 858783744,
            "metadata": {}
        },
        "flavor": {
            "id": "10186986-78f8-428e-b1b6-dcf9297a655b",
            "name": "1-1-20",
            "ram": 1024,
            "vcpus": 1,
            "disk": 20,
            "swap": 0,
            "links": [
                {
                    "rel": "self",
                    "href": "http://192.168.0.39:8774/v2.1/flavors/10186986-78f8-428e-b1b6-dcf9297a655b",
                    "type": null
                },
                {
                    "rel": "bookmark",
                    "href": "http://192.168.0.39:8774/flavors/10186986-78f8-428e-b1b6-dcf9297a655b",
                    "type": null
                }
            ],
            "OS-FLV-EXT-DATA:ephemeral": 0,
            "rxtx_factor": 1.0,
            "OS-FLV-DISABLED:disabled": false,
            "rxtx_quota": null,
            "rxtx_cap": null,
            "os-flavor-access:is_public": true
        },
        "accessIPv4": "",
        "accessIPv6": "",
        "status": "active",
        "progress": 0,
        "fault": null,
        "hostId": "b701e41eb5698066de2725f7aed99598bb4f22946da48fbe8114112a",
        "updated": "2020-09-22T01:45:41.000+00:00",
        "created": "2020-09-22T01:45:34.000+00:00",
        "metadata": {},
        "uuid": null,
        "adminPass": null,
        "config_drive": "",
        "tenant_id": "e7153f8613d04f52a06b38a15c607cd5",
        "user_id": "10efbccf3ac147beb7d5ea7e3ad46188",
        "key_name": null,
        "security_groups": [
            {
                "name": "default"
            }
        ],
        "OS-EXT-STS:task_state": null,
        "OS-EXT-STS:power_state": "1",
        "OS-EXT-STS:vm_state": "active",
        "OS-EXT-SRV-ATTR:host": "localhost.localdomain",
        "OS-EXT-SRV-ATTR:instance_name": "instance-0000001b",
        "OS-EXT-SRV-ATTR:hypervisor_hostname": "localhost.localdomain",
        "OS-DCF:diskConfig": "MANUAL",
        "OS-EXT-AZ:availability_zone": "nova",
        "OS-SRV-USG:launched_at": "2020-09-22T01:45:41.000+00:00",
        "OS-SRV-USG:terminated_at": null,
        "os-extended-volumes:volumes_attached": []
    },
    {
        "id": "00b2e887-45f7-45e7-ad96-cd896b3cfca5",
        "name": "vm01",
        "addresses": {
            "addresses": {
                "private": [
                    {
                        "version": 4,
                        "addr": "100.0.0.4",
                        "OS-EXT-IPS-MAC:mac_addr": "fa:16:3e:9e:1b:9b",
                        "OS-EXT-IPS:type": "fixed"
                    }
                ]
            }
        },
        "links": [
            {
                "rel": "self",
                "href": "http://192.168.0.39:8774/v2.1/servers/00b2e887-45f7-45e7-ad96-cd896b3cfca5",
                "type": null
            },
            {
                "rel": "bookmark",
                "href": "http://192.168.0.39:8774/servers/00b2e887-45f7-45e7-ad96-cd896b3cfca5",
                "type": null
            }
        ],
        "image": {
            "id": "fc82ac33-899f-4afb-a250-1d1fc099fdc0",
            "status": "ACTIVE",
            "name": "CentOS-7.8",
            "progress": 100,
            "minRam": 0,
            "minDisk": 0,
            "created": "2020-09-16T02:52:13.000+00:00",
            "updated": "2020-09-16T02:52:18.000+00:00",
            "links": [
                {
                    "rel": "self",
                    "href": "http://192.168.0.39:8774/v2.1/images/fc82ac33-899f-4afb-a250-1d1fc099fdc0",
                    "type": null
                },
                {
                    "rel": "bookmark",
                    "href": "http://192.168.0.39:8774/images/fc82ac33-899f-4afb-a250-1d1fc099fdc0",
                    "type": null
                },
                {
                    "rel": "alternate",
                    "href": "http://172.16.0.250:9292/images/fc82ac33-899f-4afb-a250-1d1fc099fdc0",
                    "type": "application/vnd.openstack.image"
                }
            ],
            "metaData": {},
            "OS-EXT-IMG-SIZE:size": 858783744,
            "metadata": {}
        },
        "flavor": {
            "id": "10186986-78f8-428e-b1b6-dcf9297a655b",
            "name": "1-1-20",
            "ram": 1024,
            "vcpus": 1,
            "disk": 20,
            "swap": 0,
            "links": [
                {
                    "rel": "self",
                    "href": "http://192.168.0.39:8774/v2.1/flavors/10186986-78f8-428e-b1b6-dcf9297a655b",
                    "type": null
                },
                {
                    "rel": "bookmark",
                    "href": "http://192.168.0.39:8774/flavors/10186986-78f8-428e-b1b6-dcf9297a655b",
                    "type": null
                }
            ],
            "OS-FLV-EXT-DATA:ephemeral": 0,
            "rxtx_factor": 1.0,
            "OS-FLV-DISABLED:disabled": false,
            "rxtx_quota": null,
            "rxtx_cap": null,
            "os-flavor-access:is_public": true
        },
        "accessIPv4": "",
        "accessIPv6": "",
        "status": "active",
        "progress": 0,
        "fault": null,
        "hostId": "b701e41eb5698066de2725f7aed99598bb4f22946da48fbe8114112a",
        "updated": "2020-09-22T01:11:51.000+00:00",
        "created": "2020-09-16T06:07:34.000+00:00",
        "metadata": {},
        "uuid": null,
        "adminPass": null,
        "config_drive": "",
        "tenant_id": "e7153f8613d04f52a06b38a15c607cd5",
        "user_id": "10efbccf3ac147beb7d5ea7e3ad46188",
        "key_name": null,
        "security_groups": [
            {
                "name": "default"
            }
        ],
        "OS-EXT-STS:task_state": null,
        "OS-EXT-STS:power_state": "1",
        "OS-EXT-STS:vm_state": "active",
        "OS-EXT-SRV-ATTR:host": "localhost.localdomain",
        "OS-EXT-SRV-ATTR:instance_name": "instance-0000000a",
        "OS-EXT-SRV-ATTR:hypervisor_hostname": "localhost.localdomain",
        "OS-DCF:diskConfig": "AUTO",
        "OS-EXT-AZ:availability_zone": "nova",
        "OS-SRV-USG:launched_at": "2020-09-16T06:07:41.000+00:00",
        "OS-SRV-USG:terminated_at": null,
        "os-extended-volumes:volumes_attached": []
    }
]
```



