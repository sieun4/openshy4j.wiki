# Request

## URL

| 메소드 | 경로                     | 설명                   |
| ------ | ------------------------ | ---------------------- |
| PUT    | /server/:serverID/action | Server Status 변경하기 |

## Parameter Description

| 변수명 | 타입   | 설명                      |
| ------ | ------ | ------------------------- |
| action | String | enum 된 상태값을 입력한다 |

```
public enum Action {
   /** Pause the server */
   PAUSE, 
   /** UnPause the paused server */
   UNPAUSE, 
   /** Stop the server */
   STOP, 
   /** Start the server */
   START, 
   /** Lock the server */
   LOCK, 
   /** Unlock a locked server */
   UNLOCK, 
   /** Suspend a server */
   SUSPEND, 
   /** Resume a suspended server */
   RESUME, 
   /** Rescue the server */
   RESCUE, 
   /** Unrescue the server */
   UNRESCUE, 
   /** Shelve the server */
   SHELVE, 
   /** Remove a shelved instance from the compute node */
   SHELVE_OFFLOAD, 
   /** Unshelve the server */
   UNSHELVE,
   /** Force delete the server */
   FORCEDELETE
}
```





## Header

```
Content-Type: application/json
```

------

# Response

### 

### SUCCESS

```json
ACTION.TYPE
```



