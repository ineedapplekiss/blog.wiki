## 收集form_id
收集form_id，有机会就调用

- 请求方式：**POST**
- 端点地址：**https://wechat.mlily.com/api/wxapp/gift/loginmission**

###### 请求参数

| 参数名 		| 类型 	 | 是否必选 	| 说明    |
| ------- 		| ------ | -------      | ------ |
| form_id 		| string | yes 		| 说明   |

###### 返回值示例
```json
{
  "code": 1,
  "msg": "成功!",
  "data": ""
}
```

## 床垫详情
床垫详情页数据，可以查看各种状态

* -2 => "点赞不够失败",
* -1 => "未打卡失败",
* 0  => "未发奖",
* 1  => "待支付",
* 2  => "打卡进行中",
* 3  => "打卡任务完成",
* 4  => "退款申请中",
* 3  => "退款完成",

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
        "status": 1,
        "status_text": "待支付",
        "order_id": "2"
    }
}

{
    "code": 1,
    "msg": "查询成功!",
    "data": {
        "status": 2,
        "status_text": "打卡进行中",
        "report_id": "1",
        "report_status": "1",//1 写完 0 没写 -1没开始没到写的时候
    }
}
```

## 订单详情
支付前取大奖详情，价格运费之类数据

- 请求方式：**POST**
- 端点地址：**https://wechat.mlily.com/api/wxapp/gift/payinfo**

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
  "data": {
        "addr_id": "1"
  }  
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
| addr_id 		| string | yes 		| 收货地址   |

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
- 端点地址：**https://wechat.mlily.com/api/wxapp/gift/savereport**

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

## 浏览体验报告（自己的报告列表）
- 请求方式：**POST**
- 端点地址：**https://wechat.mlily.com/api/wxapp/gift/myreportlist**

###### 请求参数

| 参数名 		| 类型 	 | 是否必选 	| 说明    |
| ------- 		| ------ | -------      | ------ |
| 无			| string | yes 		| 无 	|

###### 返回值示例
```json
{
    "code": 1,
    "msg": "报告列表",
    "data": {
        "report_list": [
            {
                "id": 1,
                "team_gift_id": 7,
                "score": {
                    "score_1": "2",
                    "score_2": "3",
                    "score_3": "4"
                },
                "status": 1,
                "con": "好好",
                "zan_num": 1,
                "zan_detail": {
                    "3": {
                        "user_nickname": "",
                        "avatar": ""
                    }
                },
                "is_zf": 1,
                "save_time": "1小时前",
                "report_pic_list": [
                    {
                        "report_id": 1,
                        "s_pic": "http://tyg.com/upload/1a7f7ec394330ded05c902911a9ab2d8",
                        "b_pic": "http://tyg.com/upload/1a7f7ec394330ded05c902911a9ab2d8"
                    },
                    {
                        "report_id": 1,
                        "s_pic": "http://tyg.com/upload/baaf2f3cd921bf911daf9af4e0fee784",
                        "b_pic": "http://tyg.com/upload/baaf2f3cd921bf911daf9af4e0fee784"
                    },
                    {
                        "report_id": 1,
                        "s_pic": "http://tyg.com/data1/www/tyg.com/public/upload/20190422/c8a20b6abb17613382569c6090b6b638_s.JPG",
                        "b_pic": "http://tyg.com/upload/20190422/c8a20b6abb17613382569c6090b6b638.JPG"
                    },
                    {
                        "report_id": 1,
                        "s_pic": "http://tyg.com/data1/www/tyg.com/public/upload/20190422/f4e485286df6da7c5339a35824587c4d_s.JPG",
                        "b_pic": "http://tyg.com/upload/20190422/f4e485286df6da7c5339a35824587c4d.JPG"
                    },
                    {
                        "report_id": 1,
                        "s_pic": "http://tyg.com/upload/20190422/470631bd4c795e0ce97ba85c6543bc5c_s.JPG",
                        "b_pic": "http://tyg.com/upload/20190422/470631bd4c795e0ce97ba85c6543bc5c.JPG"
                    }
                ]
            },
            {
                "id": 2,
                "team_gift_id": 7,
                "score": {
                    "score_1": "2",
                    "score_2": "3",
                    "score_3": "4"
                },
                "status": 1,
                "con": "好好",
                "zan_num": 1,
                "save_time": "1小时前",
                "zan_detail": {
                    "3": {
                        "user_nickname": "",
                        "avatar": ""
                    }
                },
                "is_zf": 0,
                "save_time": 1555948841,
                "report_pic_list": [
                    {
                        "report_id": 2,
                        "s_pic": "http://tyg.com/data1/www/tyg.com/public/upload/20190422/5a174da07cb2fe9d9ed1f27da1a29414_b.JPG",
                        "b_pic": "http://tyg.com/upload/20190422/5a174da07cb2fe9d9ed1f27da1a29414.JPG"
                    }
                ]
            }
        ]
    }
}
```

## 浏览体验报告（有其他人报告的列表）
- 请求方式：**POST**
- 端点地址：**https://wechat.mlily.com/api/wxapp/gift/reportlist**

###### 请求参数

| 参数名 		| 类型 	 | 是否必选 	| 说明    |
| ------- 		| ------ | -------      | ------ |
| report_id		| string | yes 		|转发的报告id |
| page			| string | no 		|页码	 |

###### 返回值示例
```json
{
    "code": 1,
    "msg": "报告列表",
    "data": {
        "total": "总数量",
        "pages": "总页数",
        "cur_page": "1",
        "report_list": [
            {
                "id": 1,
                "team_gift_id": 7,
                "score": {
                    "score_1": "2",
                    "score_2": "3",
                    "score_3": "4"
                },
                "status": 1,
                "con": "好好",
                "zan_num": 1,
                "zan_detail": {
                    "3": {
                        "user_nickname": "",
                        "avatar": ""
                    }
                },
                "is_zf": 1,
                "save_time": "1小时前",
                "report_pic_list": [
                    {
                        "report_id": 1,
                        "s_pic": "http://tyg.com/upload/1a7f7ec394330ded05c902911a9ab2d8",
                        "b_pic": "http://tyg.com/upload/1a7f7ec394330ded05c902911a9ab2d8"
                    },
                    {
                        "report_id": 1,
                        "s_pic": "http://tyg.com/upload/baaf2f3cd921bf911daf9af4e0fee784",
                        "b_pic": "http://tyg.com/upload/baaf2f3cd921bf911daf9af4e0fee784"
                    },
                    {
                        "report_id": 1,
                        "s_pic": "http://tyg.com/data1/www/tyg.com/public/upload/20190422/c8a20b6abb17613382569c6090b6b638_s.JPG",
                        "b_pic": "http://tyg.com/upload/20190422/c8a20b6abb17613382569c6090b6b638.JPG"
                    },
                    {
                        "report_id": 1,
                        "s_pic": "http://tyg.com/data1/www/tyg.com/public/upload/20190422/f4e485286df6da7c5339a35824587c4d_s.JPG",
                        "b_pic": "http://tyg.com/upload/20190422/f4e485286df6da7c5339a35824587c4d.JPG"
                    },
                    {
                        "report_id": 1,
                        "s_pic": "http://tyg.com/upload/20190422/470631bd4c795e0ce97ba85c6543bc5c_s.JPG",
                        "b_pic": "http://tyg.com/upload/20190422/470631bd4c795e0ce97ba85c6543bc5c.JPG"
                    }
                ]
            },
            {
                "id": 2,
                "team_gift_id": 7,
                "score": {
                    "score_1": "2",
                    "score_2": "3",
                    "score_3": "4"
                },
                "status": 1,
                "con": "好好",
                "zan_num": 1,
                "save_time": "1小时前",
                "zan_detail": {
                    "3": {
                        "user_nickname": "",
                        "avatar": ""
                    }
                },
                "is_zf": 0,
                "save_time": 1555948841,
                "report_pic_list": [
                    {
                        "report_id": 2,
                        "s_pic": "http://tyg.com/data1/www/tyg.com/public/upload/20190422/5a174da07cb2fe9d9ed1f27da1a29414_b.JPG",
                        "b_pic": "http://tyg.com/upload/20190422/5a174da07cb2fe9d9ed1f27da1a29414.JPG"
                    }
                ]
            }
        ]
    }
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
    "msg": "报告详细信息",
    "data": {
        "report_info": {
            "id": 1,
            "team_gift_id": 7,
            "score": {
                "score_1": "2",
                "score_2": "3",
                "score_3": "4"
            },
            "status": 1,
            "con": "好好",
            "zan_num": 1,
            "save_time": "1小时前",
            "zan_detail": {
                "3": {
                    "user_nickname": "",
                    "avatar": ""
                }
            },
            "is_zf": 1,
            "report_pic_list": [
                {
                    "b_pic": "http://tyg.com/upload/1a7f7ec394330ded05c902911a9ab2d8",
                    "s_pic": "http://tyg.com/upload/1a7f7ec394330ded05c902911a9ab2d8"
                },
                {
                    "b_pic": "http://tyg.com/upload/baaf2f3cd921bf911daf9af4e0fee784",
                    "s_pic": "http://tyg.com/upload/baaf2f3cd921bf911daf9af4e0fee784"
                },
                {
                    "b_pic": "http://tyg.com/upload/20190422/5a174da07cb2fe9d9ed1f27da1a29414.JPG",
                    "s_pic": "http://tyg.com/data1/www/tyg.com/public/upload/20190422/5a174da07cb2fe9d9ed1f27da1a29414_b.JPG"
                },
                {
                    "b_pic": "http://tyg.com/upload/20190422/c8a20b6abb17613382569c6090b6b638.JPG",
                    "s_pic": "http://tyg.com/data1/www/tyg.com/public/upload/20190422/c8a20b6abb17613382569c6090b6b638_s.JPG"
                },
                {
                    "b_pic": "http://tyg.com/upload/20190422/f4e485286df6da7c5339a35824587c4d.JPG",
                    "s_pic": "http://tyg.com/data1/www/tyg.com/public/upload/20190422/f4e485286df6da7c5339a35824587c4d_s.JPG"
                },
                {
                    "b_pic": "http://tyg.com/upload/20190422/470631bd4c795e0ce97ba85c6543bc5c.JPG",
                    "s_pic": "http://tyg.com/upload/20190422/470631bd4c795e0ce97ba85c6543bc5c_s.JPG"
                }
            ]
        }
    }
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
    "code": 1,
    "msg": "赞成功",
    "data": ""
}

{
    "code": 0,
    "msg": "不可重复点赞",
    "data": ""
}
```

## 申请退还押金
- 请求方式：**POST**
- 端点地址：**https://wechat.mlily.com/api/wxapp/gift/getrefund**

###### 请求参数

| 参数名 		| 类型 	 | 是否必选 	| 说明    |
| ------- 		| ------ | -------      | ------ |
| form_id		| string | yes 		| form_id    |
| gift_id		| string | yes 		| gift_id    |

###### 返回值示例
```json
{
    "code": 1,
    "msg": "申请退款成功",
    "data": ""
}
```
