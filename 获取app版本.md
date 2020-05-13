## 请求URL http://host/api/merchants/v1?act=getAppVersion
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
        "description": "Android版本更新迭代v0.0.6",
        "downloadAndroidLink": "https://www.hengyunwangke.cn/suixinling/tools/suixinling_user_0420_1.apk",
        "downloadIOSLink": "https://www.hengyunwangke.cn",
        "type": 0,
        "must": true,
        "versionString": "0",
        "want": false
    }
}
```