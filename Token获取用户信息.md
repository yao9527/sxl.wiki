## 请求URL http://host/api/merchants/v1?act=sendCodeMsg
### 请求方式 POST
### 请求头 header
|参数|类型|是否必填|注释|
|:-:|:-:|:-:|:-:|
|token|string|是|token码

#### 返回示例
```
{
    "code": 0,
    "message": "获取成功",
    "data": {
        "id": 3,
        "merchant_no": "YHBH0000000003",
        "phone": "15111111111",
        "status": 1,
        "login_num": 1,
        "last_login_time": "2020-04-08 17:29:21",
        "invite_code": "",
        "created_at": "2020-04-08 17:29:21",
        "updated_at": "2020-04-08 17:29:21"
    }
}
```