## 床垫详情
支付前取大奖详情，价格运费之类数据

- 请求方式：**POST**
- 端点地址：**https://wechat.mlily.com/api/wxapp/gift/info**

###### 请求参数

| 参数名 		| 类型 	 | 是否必选 	| 说明    |
| ------- 		| ------ | -------      | ------ |
| gift_id		| string | yes 		| 说明    |

###### 返回值示例
```json
{
    "code": 1,
    "msg": "查询成功!",
    "data": {
        "name": "传奇7号智能薄垫体验大奖",
        "goods_price": "2999.00",
        "freight": "0.00",
        "price": "1499.00",
        "order_id": 1
    }
}
```

## 设置收货地址
设置大奖的收货地址

- 请求方式：**POST**
- 端点地址：**https://wechat.mlily.com/api/wxapp/gift/setaddr**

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
  "msg": "设置成功!",
  "data": ""
}
```

## 支付订单
支付订单，获取支付需要的参数

- 请求方式：**POST**
- 端点地址：**https://wechat.mlily.com/api/wxapp/wxpay/wxpay**

###### 请求参数

| 参数名 		| 类型 	 | 是否必选 	| 说明    |
| ------- 		| ------ | -------      | ------ |
| order_id		| string | yes 		| 说明    |
| order_detail 		| string | yes 		| 订单备注   |

###### 返回值示例
```json
{
    "code": 1,
    "msg": "支付",
    "data": {
        "appId": "wx11c680411926466d",
        "nonceStr": "4CJNamCKPl6UUX4H",
        "package": "prepay_id=wx22234004313308ca7fbdeb062549607014",
        "signType": "MD5",
        "timeStamp": "1555947604",
        "paySign": "DFEBFCAF226256FD74C27339E70242EB"
    }
}
```

## 上传图片
填写体验报告时上传图片接口
本地保存 pic_id, 提交体检报告时拼接成字符串pic_ids = ”1,2,3,4,5“ 提交给接口
- 请求方式：**POST**
- 端点地址：**https://wechat.mlily.com/api/wxapp/gift/upload**

###### 请求参数

| 参数名 		| 类型 	 | 是否必选 	| 说明    |
| ------- 		| ------ | -------      | ------ |
| report_id		| string | yes 		| 说明    |
| file 			| string | yes 		| 说明   |

###### 返回值示例
```json
{
    "code": 1,
    "msg": "上传成功!",
    "data": {
        "pic_id": 1,
        "b_url": "http://tyg.com/upload/20190422/470631bd4c795e0ce97ba85c6543bc5c.JPG", //大图
        "s_url": "http://tyg.com/upload/20190422/470631bd4c795e0ce97ba85c6543bc5c_s.JPG" //小图
    }
}
```

## 上传体验报告

- 请求方式：**POST**
- 端点地址：**https://wechat.mlily.com/api/wxapp/gift/save**

###### 请求参数

| 参数名 		| 类型 	 | 是否必选 	| 说明    |
| ------- 		| ------ | -------      | ------ |
| report_id		| string | yes 		| 报告id    |
| form_id 		| string | yes 		| 说明   |
| pic_ids 		| string | yes 		| 图片id逗号拼接   |
| score_1 		| string | yes 		| 软硬度   |
| score_2 		| string | yes 		| 支撑性   |
| score_3 		| string | yes 		| 舒适度   |
| con 			| string | yes 		| 评价文案   |

###### 返回值示例
```json
{
  "code": 1,
  "msg": "成功!",
  "data": ""
}
```

## 转发体验报告

- 请求方式：**POST**
- 端点地址：**https://wechat.mlily.com/api/wxapp/gift/sharereport**

###### 请求参数

| 参数名 		| 类型 	 | 是否必选 	| 说明    |
| ------- 		| ------ | -------      | ------ |
| report_id		| string | yes 		| 报告id    |

###### 返回值示例
```json
{
    "code": 1,
    "msg": "分享成功",
    "data": ""
}
```

## 取体验报告转发模板内容

- 请求方式：**POST**
- 端点地址：**https://wechat.mlily.com/api/wxapp/gift/getreporttem**


###### 返回值示例
```json
{
    "code": 1,
    "msg": "报告转发文案",
    "data": "文案内容"
}
```


## 浏览体验报告（列表）
- 请求方式：**POST**
- 端点地址：**https://wechat.mlily.com/api/wxapp/gift/reportlist**

###### 请求参数

| 参数名 		| 类型 	 | 是否必选 	| 说明    |
| ------- 		| ------ | -------      | ------ |
| report_id		| string | yes 		| 报告id    |

###### 返回值示例
```json
{
    "code": 1,
    "msg": "分享成功",
    "data": ""
}
```

## 浏览体验报告 （单个）
- 请求方式：**POST**
- 端点地址：**https://wechat.mlily.com/api/wxapp/gift/reportinfo**

###### 请求参数

| 参数名 		| 类型 	 | 是否必选 	| 说明    |
| ------- 		| ------ | -------      | ------ |
| report_id		| string | yes 		| 报告id    |

###### 返回值示例
```json
{
    "code": 1,
    "msg": "分享成功",
    "data": ""
}
```

## 点赞体验报告
- 请求方式：**POST**
- 端点地址：**https://wechat.mlily.com/api/wxapp/gift/zanreport**

###### 请求参数

| 参数名 		| 类型 	 | 是否必选 	| 说明    |
| ------- 		| ------ | -------      | ------ |
| report_id		| string | yes 		| 报告id    |
| form_id		| string | yes 		| form_id    |

###### 返回值示例
```json
{
    "code": 0,
    "msg": "不可重复点赞",
    "data": ""
}
```

## 申请退还押金
- 请求方式：**POST**
- 端点地址：**https://wechat.mlily.com/api/wxapp/gift/sharereport**

###### 请求参数

| 参数名 		| 类型 	 | 是否必选 	| 说明    |
| ------- 		| ------ | -------      | ------ |
| report_id		| string | yes 		| 报告id    |

###### 返回值示例
```json
{
    "code": 1,
    "msg": "分享成功",
    "data": ""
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