## 请求URL http://host/api/merchants/v1?act=getAppStatus
### 请求方式 POST
### 请求头 headers
|参数|类型|是否必填|注释|
|:-:|:-:|:-:|:-:|
|token|string|是|token码
### 请求body 
|参数|类型|是否必填|注释|
|:-:|:-:|:-:|:-:|
|channel_name|string|是|渠道名称
|version|string|是|版本号
### 请求示例
```
{
    "channel_name":"360",
    "version":"v1.1"
}
```
#### 返回示例
```
{
    "code": 0,
    "message": "获取成功",
    "data": {
        "id": 4,
        "channel_name": "360",
        "version": "v1.1",
        "status": 0,
        "created_at": "2020-07-09 16:22:16"
    }
}
```