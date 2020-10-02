
# **URL**
|METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
|PUT| `/v2/images` |이미지 수정 요청|


# **Parameters** 
|KEY | TYPE | DESCRIPTION |
|:---:|:---:|:---:|
|name|String|이미지 이름|
|description|String|이미지 설명|
|imageId|String|이미지 ID|


# **Header**
```
Content-Type: multipart/form-data
```

# **Response: Success**
```
{
    "이미지가 수정되었습니다."
}
```