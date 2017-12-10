Welcome to the school wiki!

# 用户登录
> GET /school/user/login/{usermobile}/{userpass}
- **usermobile** ：用户手机号；
- **userpass** ：用户密码（md5加密后的）；
## 返回数据
```javascript
  {
    errCode: 0,
    errMsg: "登录成功",
    dataList: []
  }
```
## 返回参数说明
* errCode: 0--登录成功 1--用户不存在 2--用户密码错误 
* dataList: 当errCode:0时返回用户的信息