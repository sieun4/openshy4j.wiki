
# **URL**
|METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
|post| `/v2/images` |이미지 생성 요청|


# **Parameters** 
|KEY | TYPE | DESCRIPTION |
|:---:|:---:|:---:|
|name|String|이미지 이름|
|description|String|이미지 설명|
|diskFormat|String|이미지 디스크 포맷|
|file|MultipartFile|이미지 파일|


# **Header**
```
Content-Type: multipart/form-data
```

# **Response: Success**
```
{
    "이미지가 생성되었습니다."
}
```