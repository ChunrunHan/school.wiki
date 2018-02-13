# 获取用户列表
> GET /school/user/search/{page}/{size}
* page: 页数
* size: 每页显示多少
## 返回数据
```
{
    "errCode": 0,
    "errMsg": "获取数据成功",
    "dataList": [
        {
            "id": "258ff82337804a24a0156bedf1cbefab",
            "username": "ycc",
            "mobile": "15020030796",
            "password": "e10adc3949ba59abbe56e057f20f883e",
            "role": 0,
            "avatar": null
        },
        {
            "id": "2f9d5d8112bb4fe09484dec050cf5e05",
            "username": "超级",
            "mobile": "13371495689",
            "password": "81dc9bdb52d04dc20036dbd8313ed055",
            "role": 2,
            "avatar": null
        }
    ]
}
```
## 返回数据说明
* errCode：1-- 没有更多数据了 

# 新增用户
> POST /school/user/register
## 上传数据
``` javascript
{
   username：username,
   mobile: mobile,
   password: password,
   role: role
}
```
## 上传数据说明
* username: string(20) 用户名
* mobile: string(11) 手机号
* password: md5加密 密码
* role: 0-- 普通用户 1-- 社团管理员  2-- 超级管理员
## 返回数据说明
```
{
  errCode：0,
  errMsg:'用户注册成功',
  dataList:[]
}
```
* errCode: 0-- 成功 1-- 已存在（手机号已注册） 2--失败
# 删除用户
> DEL /school/user/delete/{id}
## 返回数据
```
{
    errCode: 0,
    errMsg: '删除成功',
    dataList: []
}
```
# 编辑用户
> PUT /school/user/edit
## 上传数据
``` javascript
{
   id：id,
   username：username,
   mobile: mobile,
   password: password,
   role: role
}
```
# 根据用户名查询用户
> get /school/user/search/name/:username/:page/:size
## 返回数据参考获取用户

# 根据用户角色查询用户
> get /school/user/search/role/:userrole/:page/:size
## 返回数据参考获取用户


# 新增电话
> POST /school/phone/add
## 上传数据
``` javascript
{
   contacts：contacts,
   mobile: mobile,
   memo: memo
}
```
## 上传数据说明
* contacts: string(45) 联系部门
* mobile: string(11) 手机号
* memo: string(50) 描述
## 返回数据说明
```
{
  errCode：0,
  errMsg:'联系电话添加成功',
  dataList:[]
}
```
* errCode: 0-- 成功 1-- 已存在（电话已存在） 2--失败

# 获得电话列表
> GET /school/phone/search/{page}/{size}
* 返回值参考获得所有用户接口

# 删除电话信息
> DEL /school/phone/delete/{id}
* 返回值参考删除用户接口

# 修改电话信息
> PUT /school/phone/edit
## 上传数据
``` javascript
{
   id：id,
   contacts：contacts,
   mobile: mobile,
   memo: memo
}
```