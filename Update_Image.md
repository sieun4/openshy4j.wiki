
# **URL**
|METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
|post| `/v2/images//updateImageRequest` |이미지 수정 요청|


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
    // 화면으로 구성하였습니다.
}
```