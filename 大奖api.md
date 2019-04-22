## 床垫详情

## 设置收货地址
setaddr
## 支付订单

## 上传图片

## 上传体验报告

## 转发体验报告

## 取体验报告转发模板内容

## 浏览体验报告（列表）

## 浏览体验报告 （单个）

## 点赞体验报告

## 申请退还押金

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