# HOST: 114.215.149.11

# 接口错误返回信息为 
`
{
  error: '错误信息'
}
`

## 获取版本号
`get  /api/client_version/index`
##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
| client_version | false| string |版本号 |

#####返回示例  latest 最新的版本号 
```json
{
  "force_update": false,
  "message": "",
  "latest": "1.0.0",
  "download_url": "http://fir.im/wsxzs"
}
```

##发送注册验证码接口
`get  /api/users/send_regist_code`
##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
| mobile | true| string |手机号 |

##### 返回示例
```
{
  "success": true
}
```

##发送忘记密码 验证码接口
`get  /api/users/send_forget_password_code`
##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
| mobile | true| string |手机号 |

##### 返回示例
```
{
  "success": true
}
```

##用户登录接口
`post  /api/users/login`
##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
| mobile | true| string |手机号 |
| password | false| string |密码 |

##### 返回示例
```
{
  "private_id": "dd74398879aaa86788b55a9ecfb1816b",
  "email": null,
  "mobile": "13681448040",
  "created_at": "2016-03-28T06:43:26.000Z",
  "updated_at": "2016-03-28T06:50:43.000Z"
}
```

## 用户注册接口
`POST  /api/users`

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
| email | false | string | 邮箱 |
|mobile | true | string |手机号|
|code | true | string | 手机验证码 |
|password | true | string |密码|
|password_confirmation | true | string |确认密码|


####返回示例

```json
{
  "private_id": "dd74398879aaa86788b55a9ecfb1816b",
  "email": null,
  "mobile": "13681448040",
  "created_at": "2016-03-28T06:43:26.000Z",
  "updated_at": "2016-03-28T06:50:43.000Z"
}
```


## 搜索好友接口
`GET  /api/users/search`
##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
| keyword | true| string | 关键字 |

##### 返回示例
```
[
  {
    "private_id": "3b55f21bbd4c651d8f120bef64664cab",
    "email": "abc@test.com",
    "mobile": "",
    "nickname" : "",
    "signing" : "",
    "avatar" : "",
    "created_at": "2016-03-16T15:23:00.000+08:00",
    "updated_at": "2016-03-16T15:23:00.000+08:00"
  }
]
```

##修改用户信息接口
`post  /api/users/update_info`
##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
| private_id | true| string |用户唯一id |
| nickname | false| string | 昵称 |
|signing | false| string |个性签名 |


##### 返回示例
```
  {
    "private_id": "3b55f21bbd4c651d8f120bef64664cab",
    "email": "abc@test.com",
    "mobile": "",
    "nickname" : "",
    "signing" : "",
    "avatar" : "",
    "created_at": "2016-03-16T15:23:00.000+08:00",
    "updated_at": "2016-03-16T15:23:00.000+08:00"
  }
```


##用户关注好友接口
`post  /api/users/follow`
##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
| private_id | true| string |用户唯一id |
| to_user_mobile | true| string | 被关注人的手机号 |

##### 返回示例
```
  {
    "private_id": "3b55f21bbd4c651d8f120bef64664cab",
    "email": "abc@test.com",
    "mobile": "",
    "nickname" : "",
    "signing" : "",
    "avatar" : "",
    "created_at": "2016-03-16T15:23:00.000+08:00",
    "updated_at": "2016-03-16T15:23:00.000+08:00"
  }
```

##用户好友列表接口
`get  /api/users/friends`
##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
| private_id | true| string |用户唯一id |

##### 返回示例
```
[
  {
    "private_id": "3b55f21bbd4c651d8f120bef64664cab",
    "email": "abc@test.com",
    "mobile": "",
    "nickname" : "",
    "signing" : "",
    "avatar" : "",
    "created_at": "2016-03-16T15:23:00.000+08:00",
    "updated_at": "2016-03-16T15:23:00.000+08:00"
  }
]
```


## 修改密码接口
`POST  /api/users/change_password`

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
| email | false | string | 邮箱 |
|mobile | true | string |手机号|
|code | true | string | 手机验证码 |
|password | true | string |密码|
|password_confirmation | true | string |确认密码|


####返回示例

```json
{
  "private_id": "dd74398879aaa86788b55a9ecfb1816b",
  "email": null,
  "mobile": "13681448040",
  "created_at": "2016-03-28T06:43:26.000Z",
  "updated_at": "2016-03-28T06:50:43.000Z"
}
```

## 商品列表
`GET /api/products`  

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
| private_id | true | string | 用户唯一标识码 |

####返回示例

```json
[
  {
    "id": 1,
    "user_id": 1,
    "name": "打火机",
    "stock": 20,
    "price": "1.1",
    "remark": null,
    "created_at": "2016-03-16T02:24:25.000Z",
    "updated_at": "2016-03-16T02:24:25.000Z"
  },
  {
    "id": 5,
    "user_id": 1,
    "name": "打火机3",
    "stock": 20,
    "price": "1.1",
    "remark": null,
    "created_at": "2016-03-16T02:30:34.000Z",
    "updated_at": "2016-03-16T02:30:34.000Z"
  }
]
```


## 创建商品
`POST /api/products`  

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
| private_id | true | string | 用户唯一标识码 |
| name | true | string | 商品名称 |
| stock| true| Integer| 商品库存数量 |
| price| false| Float| 商品单价 |
| remark| false| string| 备注|

####返回示例

```json
{
  "id": 3,
  "user_id": 1,
  "name": "打火机2",
  "stock": 20,
  "price": "1.1",
  "remark": null,
  "created_at": "2016-03-16T02:30:24.000Z",
  "updated_at": "2016-03-16T02:30:24.000Z"
}
```

## 删除商品
`GET /api/products/delete`  

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
| private_id | true | string | 用户唯一标识码 |
| product_id | true | string | 商品id |

####返回示例

```json
{
  "id": 3,
  "user_id": 1,
  "name": "打火机2",
  "stock": 20,
  "price": "1.1",
  "remark": null,
  "created_at": "2016-03-16T02:30:24.000Z",
  "updated_at": "2016-03-16T02:30:24.000Z"
}
```


##分享(指派)订单
`POST /api/orders/share`
##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
| private_id | true | string | 用户唯一标识码 |
| target_private_id | true | string |  对象用户的唯一标识码 | 
| order_no | true | string |  订单编号 | 

##### 返回示例

```json
  {
    "id": 2,
    "order_no": "201603161936350347",
    "status": "pending",
    "name": "zhangc",
    "address": "avc",
    "phone": "12121212",
    "remark": null,
    "express_no": null,
    "express_id": null,
    "total_price": "2.4",
    "proxy_id": null,
    "proxy_name": null,
    "products": [
      {
        "id": 1,
        "name": "abc",
        "count": 1,
        "price": "1.2"
      },
      {
        "id": 5,
        "name": "abcde",
        "count": 1,
        "price": "1.2"
      }
    ]
  }
```

## 修改订单快递单号
`POST /api/orders/delivery`
##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
| private_id | true | string | 用户唯一标识码 |
| order_no | true | string |  订单编号 | 
|express_id| true|string| 快递名称id |
|express_no| true|string| 快递单号 |
|shipper_name| false|string| 发货人姓名 |
|shipper_address| false|string| 发货人地址 |
|shipper_mobile| false|string| 发货人联系电话 |

##### 返回示例

```json
  {
    "id": 2,
    "order_no": "201603161936350347",
    "status": "pending",
    "name": "zhangc",
    "address": "avc",
    "phone": "12121212",
    "remark": null,
    "express_no": null,
    "express_id": null,
    "total_price": "2.4",
    "proxy_id": null,
    "proxy_name": null,
    "products": [
      {
        "id": 1,
        "name": "abc",
        "count": 1,
        "price": "1.2"
      },
      {
        "id": 5,
        "name": "abcde",
        "count": 1,
        "price": "1.2"
      }，
     "shipper_name": '',
     "shipper_address": '',    
     "shipper_mobile": ''
    ]
  }
```

## 订单列表
`GET /api/orders`  

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
| private_id | true | string | 用户唯一标识码 |
| status | true | string |  订单状态 pending 为待处理  finished 为已处理| 

####返回示例

##返回的status 有三种情况  pending  pending_delivery delivering    分别为 新创建订单  待发货订单  已发货订单

```json
[
  {
    "id": 2,
    "order_no": "201603161936350347",
    "status": "pending",
    "name": "zhangc",
    "address": "avc",
    "phone": "12121212",
    "remark": null,
    "express_no": null,
    "express_id": null,
    "total_price": "2.4",
    "proxy_id": null,
    "proxy_name": null,
    "products": [
      {
        "id": 1,
        "name": "abc",
        "count": 1,
        "price": "1.2"
      },
      {
        "id": 5,
        "name": "abcde",
        "count": 1,
        "price": "1.2"
      },
     "shipper_name": '',
     "shipper_address": '',    
     "shipper_mobile": ''
    ]
  },
  {
    "id": 1,
    "order_no": "201603161648671986",
    "name": "zhangc",
    "address": "avc",
    "phone": "12121212",
    "remark": null,
    "express_no": null,
    "express_id": null,
    "total_price": "2.4",
    "proxy_id": null,
    "proxy_name": null,
    "products": [
      {
        "product_id": 1,
        "name": "abc",
        "count": 1,
        "price": "1.2"
      },
      {
        "product_id": 5,
        "name": "abcde",
        "count": 1,
        "price": "1.2"
      },
     "shipper_name": '',
     "shipper_address": '',    
     "shipper_mobile": ''
    ]
  }
]
```

## 创建订单
`POST /api/orders`  

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
| private_id | true | string | 用户唯一标识码 |
| name | true | string | 收货人名称 |
| address | true | string | 收货人地址 |
| phone | true | string | 收货人电话|
|remark|false | string|备注|
| products | true |string | 商品列表 这个比较重要 传的json字符串 例如  [{"id":1,"count":1},{"id":5,"count":1}]  product_id 是商品id  count是数量 我会做库存计算  |
| express_no | true | string | 快递单号|
| express_id | true | string | 快递公司id 例如 yuntong  shentong|
|total_price| false| float | 订单总金额 可以不传 我会根据商品的价格和数量来计算 |
|proxy_id | false | string | 预留字段  做代理使用|
|proxy_name | false | string | 预留字段  做代理使用|
|shipper_name| false|string| 发货人姓名 |
|shipper_address| false|string| 发货人地址 |
|shipper_mobile| false|string| 发货人联系电话 |


#####返回示例
```json
{
  "id": 2,
  "order_no": "201603161936350347",
  "status" : "pending",
  "name": "zhangc",
  "address": "avc",
  "phone": "12121212",
  "remark": null,
  "express_no": null,
  "express_id": null,
  "total_price": "2.4",
  "proxy_id": null,
  "proxy_name": null,
  "products": [
    {
      "product_id": 1,
      "name": "abc",
      "count": 1,
      "price": "1.2"
    },
    {
      "product_id": 5,
      "name": "abcde",
      "count": 1,
      "price": "1.2"
    },
     "shipper_name": '',
     "shipper_address": '',    
     "shipper_mobile": ''
  ]
}
```


## 获取快递名称
`GET /api/logistic/com_code`
##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
|express_no | true | string | 快递号 |

##### 返回示例

```json
{
  "comCode": "",
  "num": "700074134800",
  "auto": [
    {
      "comCode": "huitongkuaidi",
      "id": "",
      "noCount": 58456,
      "noPre": "7000",
      "startTime": ""
    },
    {
      "comCode": "yuantong",
      "id": "",
      "noCount": 32705,
      "noPre": "7000",
      "startTime": ""
    },
    {
      "comCode": "jd",
      "id": "",
      "noCount": 2391,
      "noPre": "7000",
      "startTime": ""
    },
    {
      "comCode": "quanfengkuaidi",
      "id": "",
      "noCount": 32,
      "noPre": "7000",
      "startTime": ""
    },
    {
      "comCode": "bpostinter",
      "id": "",
      "noCount": 19,
      "noPre": "7000",
      "startTime": ""
    }
  ]
}
```

##获取建议列表

`GET /api/advises`

#####参数(无)

#####返回示例

```json
[
  {
    "id": 1,
    "content": "abcdefaaa",
    "created_at": "2016-03-21T02:08:41.000Z"
  }
]
```

##发布建议
`POST /api/advises`
##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
|content | true | string | 建议 |

#####返回示例

```json
{
  "id": 1,
  "content": "abcdefaaa",
  "created_at": "2016-03-21T02:08:41.665Z"
}
```

## 查询物流
`GET /api/logistic/message`
##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
|express_id | true | string |快递id  yunda |
|express_no | true | string |快递单号|

#####返回示例

```json
[
  {
    "time": "2015-05-31 13:41",
    "context": "在湖南长沙岳麓区公司胖哥服饰分部进行签收扫描，快件已被 拍照 签收"
  },
  {
    "time": "2015-05-31 09:53",
    "context": "在湖南长沙岳麓区公司胖哥服饰分部进行派件扫描；派送业务员：彭文斌；联系电话：073182034878"
  },
  {
    "time": "2015-05-31 09:34",
    "context": "到达目的地网点湖南长沙岳麓区公司胖哥服饰分部，快件将很快进行派送"
  },
  {
    "time": "2015-05-31 06:44",
    "context": "在湖南长沙岳麓区公司进行快件扫描，将发往：湖南长沙岳麓区公司胖哥服饰分部"
  },
  {
    "time": "2015-05-31 01:37",
    "context": "从湖南长沙分拨中心发出，本次转运目的地：湖南长沙岳麓区公司"
  },
  {
    "time": "2015-05-31 01:33",
    "context": "在分拨中心湖南长沙分拨中心进行卸车扫描"
  },
  {
    "time": "2015-05-30 00:28",
    "context": "在广东深圳公司进行装车扫描，即将发往：湖南长沙分拨中心"
  },
  {
    "time": "2015-05-30 00:26",
    "context": "在广东深圳公司进行到件扫描"
  },
  {
    "time": "2015-05-29 05:16",
    "context": "在广东深圳公司宝安区柒捌玖淘宝分部进行到件扫描"
  }
]
```