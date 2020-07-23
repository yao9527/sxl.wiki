## 请求URL http://host/api/merchants/v1?act=getUserInfo
### 请求方式 POST
### 请求头 headers
|参数|类型|是否必填|注释|
|:-:|:-:|:-:|:-:|
|token|string|是|token码
### 请求body 无
#### 返回示例
```
{
    "code": 0,
    "message": "获取成功",
    "data": {
        "id": 49,
        "pid": 0,
        "merchant_no": "YHBH0000000049",
        "phone": "15189763996",
        "status": 1,   //0不通过1通过2禁用3待审核
        "login_num": 1,
        "last_login_time": "2020-07-23 16:51:47",
        "invite_code": "",
        "is_delete": 0,
        "source": null,
        "is_agent": 0,
        "agent_level_id": 1,
        "agent_update_at": "2020-07-23 16:51:47",
        "wx_pay_account": null,
        "alipay_pay_account": null,
        "created_at": "2020-07-23 16:51:47",
        "updated_at": "2020-07-23 17:02:37",
        "client_ip": "58.247.201.180"
    }
}
```