
# **URL**
|METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
|DELELTE| `/v2/images` |이미지 삭제 요청|


# **Parameters** 
|KEY | TYPE | DESCRIPTION |
|:---:|:---:|:---:|
|imageId|String|이미지 ID|


# **Header**
```
Content-Type: multipart/form-data
```

# **Response: Success**
```
{
    "이미지가 삭제되었습니다."
}
```