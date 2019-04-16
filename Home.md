## 登录

登录

- 请求方式：**POST**
- 端点地址：**https://wechat.mlily.com/api/wxapp/public/login**

###### 请求参数

| 参数名 		| 类型 	 | 是否必选 	| 说明    |
| ------- 		| ------ | -------      | ------ |
| code | string | 是 		| wx.login()返回值    |
| encrypted_data | string | 是 		|    |
| iv | string | 是 		|    |
| raw_data | string | 是 		|    |
| signature | string | 是 		|    |

###### 请求值代码示例
```javascript
wx.login({
      success: loginRes => {
        // 发送 loginRes.code 到后台换取 openId, sessionKey, unionId
        console.log(loginRes)
        
        if (loginRes.code) {
          wx.getUserInfo({
            withCredentials: true,
            success: res => {
              console.log(res);
              //wx.setStorageSync('hasGetUserInfo', '1');
              wx.request({
                url: 'http://tyg.com/api/wxapp/public/login',

                method: 'POST',
                header: { 'Content-Type': "application/x-www-form-urlencoded" },
                data: {
                  code: loginRes.code,
                  encrypted_data: res.encryptedData,
                  iv: res.iv,
                  raw_data: res.rawData,
                  signature: res.signature
                },
                success: data => {
                  console.log(data.data.data.token);
                  if (data.data.code == 1) {

                    wx.showToast({
                      title: '登录成功!',
                      icon: 'success',
                      duration: 1000
                    });
                    wx.setStorageSync('user_token', data.data.data.token);


                  }

                },
                complete: () => {
                  tryingLogin = false;
                }
              });
            },
            fail: (res) => {
              console.log(res);
              tryingLogin = false;
              if (res.errMsg == "getUserInfo:cancel" || res.errMsg == "getUserInfo:fail auth deny") {
                wx.showModal({
                  title: '用户授权失败',
                  showCancel: false,
                  content: '请删除此小程序重新授权!',
                  success: function (res) {
                    if (res.confirm) {
                      console.log('用户点击确定')
                    }
                  }
                });
              }

            }
          });


        } else {
          tryingLogin = false;
        }

      
        //end
      }
    })
```

###### 返回值示例
```json
{
    "code":1,
    "msg":"登录成功!",
    "data":{
        "token":"91c6bed1b5add10cce86c44f1763308ee9b5369763fc9b597ecfe5060b9f02a9",
        "user":{
            "id":2,
            "user_type":0,
            "sex":1,
            "birthday":0,
            "score":0,
            "coin":0,
            "balance":"0.00",
            "create_time":1554887759,
            "user_status":1,
            "user_login":"",
            "user_email":"",
            "user_pass":"",
            "user_nickname":"商",
            "user_name":"",
            "province":"",
            "city":"",
            "district":"",
            "addr":"",
            "avatar":"https://wx.qlogo.cn/mmopen/vi_32/DYAIOgq83eo3mQszc0de083Y8Skuf1g716oF3YHMricQYpjlUxGjGcgiaRNib2ibia05IY9ByTibGUufnokbnrthg61w/132",
            "signature":"",
            "last_login_ip":"127.0.0.1",
            "user_activation_key":"",
            "last_login_time":1554887759,
            "name":"",
            "job":"",
            "family_num":"",
            "mobile":"",
            "status":1,
            "more":""
        }
    }
}
```


## 创建队伍

请求初始化数据

- 请求方式：**POST**
- 端点地址：**https://wechat.mlily.com/api/wxapp/team/zd**

###### 请求参数

| 参数名 		| 类型 	 | 是否必选 	| 说明    |
| ------- 		| ------ | -------      | ------ |
| form_id 		| string | 是 		| 说明   |
| username 		| string | no 		| 说明   |
| mobile 		| string | no 		| 说明   |
| job 			| string | no 		| 说明   |
| family_num 		| string | no 		| 说明   |
| province 		| string | no 		| 说明   |
| city 			| string | no 		| 说明   |
###### 请求示例代码
```javascript
<form bindsubmit="goLeavemesFn" report-submit="true">
    <view class="go_leavemes">
      <button form-type="submit">Submit</button>
    </view>
</form>

goLeavemesFn(e){
    console.log('form发生了submit事件，携带数据为：', e)

    wx.request({
      url: "http://tyg.com/api/wxapp/team/zd/",
      data: {
        formId: e.detail.formId
      },
      method: 'POST',
      header: {
        'Content-Type': "application/x-www-form-urlencoded",
        'XX-Token': wx.getStorageSync('user_token'),
        'XX-Device-Type': 'wxapp'
      },
      success: function (res) {
        console.log(res);
      }
    })
  }
```
###### 返回值示例
```json
{
  "code": 1,
  "msg": "组队成功!",
  "data": ""
}

```

## 查询门店

请求初始化数据

- 请求方式：**POST**
- 端点地址：**https://wechat.mlily.com/api/wxapp/team/shoplist**

###### 请求参数

| 参数名 		| 类型 	 | 是否必选 	| 说明    |
| ------- 		| ------ | -------      | ------ |
| city 			| string | no 		| 说明   |

###### 返回值示例
```json
{
  "code": 1,
  "msg": "查询成功!",
  "data": [
    {
      "id": 67,
      "name": "湖北",
      "city": "武汉",
      "zone": "金鑫家具城",
      "addr": "湖北省武汉市珞喻路金鑫家具城1楼"
    },
    {
      "id": 68,
      "name": "湖北",
      "city": "武汉",
      "zone": "金鑫家具城",
      "addr": "湖北省武汉市和平路金鑫家具城3楼"
    },
    {
      "id": 69,
      "name": "湖北",
      "city": "武汉",
      "zone": "红星美凯龙",
      "addr": "湖北省武汉市红星美凯龙汉西店4楼"
    },
    {
      "id": 72,
      "name": "湖北",
      "city": "武汉",
      "zone": "欧亚达",
      "addr": "湖北省武汉市汉口欧亚达国际广场店"
    }
  ]
}

```


## 加入组队

请求初始化数据

- 请求方式：**POST**
- 端点地址：**https://wechat.mlily.com/api/wxapp/team/jointeam**

###### 请求参数

| 参数名 		| 类型 	 | 是否必选 	| 说明    |
| ------- 		| ------ | -------      | ------ |
| team_id 		| string | yes 		| 说明   |
| form_id 		| string | 是 		| 说明   |

###### 返回值示例
```json
{
  "code": 1,
  "msg": "组队成功!",
  "data": ""
}
```


## 组队详细

请求初始化数据

- 请求方式：**POST**
- 端点地址：**https://wechat.mlily.com/api/wxapp/team/info**

###### 请求参数

| 参数名 		| 类型 	 | 是否必选 	| 说明    |
| ------- 		| ------ | -------      | ------ |
| team_id 		| string | yes 		| 说明   |

###### 返回值示例
```json
{
  "code": 1,
  "msg": "查询成功!",
  "data": {
    "user_list": [
      {
        "is_leader": 1,
        "uid": 2,
        "user_name": "队员1",
        "avatar": "头像",
        "add_time": "2019-04-15 10:59:19"
      },
      {
        "is_leader": 0,
        "uid": 3,
        "user_name": "队员2",
        "avatar": "头像2",
        "add_time": "2019-04-15 10:58:59"
      }
    ],
    "leader_succ_num": 1,
    "beyond": "0",
    "public_time": "2019-04-28 12:31"
  }
}
```

## 我的奖品

请求初始化数据

- 请求方式：**POST**
- 端点地址：**https://wechat.mlily.com/api/wxapp/team/giftlist**

###### 请求参数

| 参数名 		| 类型 	 | 是否必选 	| 说明    |
| ------- 		| ------ | -------      | ------ |
| 			| string | yes 		| 说明   |

###### 返回值示例
```json
{
  "code": 1,
  "msg": "奖品列表!",
  "data": [
    {
      "id": 1,
      "status": 2,
      "type": 2,
      "name": "小鸟快检",
      "status_text": "已发货"
    },
    {
      "id": 3,
      "status": 0,
      "type": 3,
      "name": "U型枕",
      "status_text": "待领取"
    }
  ]
}
```

## 领取奖品

请求初始化数据

- 请求方式：**POST**
- 端点地址：**https://wechat.mlily.com/api/wxapp/team/getgift**

###### 请求参数

| 参数名 		| 类型 	 | 是否必选 	| 说明    |
| ------- 		| ------ | -------      | ------ |
| gift_id		| string | yes 		| 说明    |
| form_id 		| string | 是 		| 说明   |

###### 返回值示例
```json
{
  "code": 1,
  "msg": "成功!",
  "data": ""
}
```

## 下一页设置地址，领取奖品

请求初始化数据

- 请求方式：**POST**
- 端点地址：**https://wechat.mlily.com/api/wxapp/team/setaddr**

###### 请求参数

| 参数名 		| 类型 	 | 是否必选 	| 说明    |
| ------- 		| ------ | -------      | ------ |
| gift_id		| string | yes 		| 说明    |
| form_id 		| string | yes 		| 说明   |
| username 		| string | yes 		| 说明   |
| mobile 		| string | yes 		| 说明   |
| province 		| string | yes 		| 说明   |
| city 			| string | yes 		| 说明   |
| addr 			| string | yes 		| 说明   |

###### 返回值示例
```json
{
  "code": 1,
  "msg": "成功!",
  "data": ""
}
```