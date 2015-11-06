# HOST: 101.200.197.162

# 接口错误返回信息为 
`
{
  error: '错误信息'
}
`

##城市列表
`GET  /api/cities.json`
#####无参数
```json
[{
  "id": 1,
  "name": "天津市",
  "created_at": "2015-10-16T11:00:41.000+08:00",
  "regions": [
    {
      "id": 1,
      "name": "奶奶区",
      "created_at": "2015-10-16T11:02:39.000+08:00",
      "warehouses": [
        {
          "id": 1,
          "name": "第一提货点1",
          "business_time": "随时1",
          "address": "我去 我也不知道1",
          "longitude": "11.111",  #经度 有可能为空
          "latitude": "2.2222",  #纬度 有可能为空
          "tel": "111111",
          "content": "瞎编的1",
          "url": "http://www.baidu.com1",
          "created_at": "2015-10-16T16:36:43.000+08:00"
        }
      ]
    },
    {
      "id": 2,
      "name": "爸爸区",
      "created_at": "2015-10-16T11:03:05.000+08:00",
      "warehouses": []
    }
  ]
}]

```

## 单一城市查询
`GET /api/cities/:id.json` 注意里面的:id 为城市id  替换就行了  

####返回示例

regions 节点为 区/县
warehouses 节点为提货点

```json
{
  "id": 1,
  "name": "天津市",
  "created_at": "2015-10-16T11:00:41.000+08:00",
  "regions": [
    {
      "id": 1,
      "name": "奶奶区",
      "created_at": "2015-10-16T11:02:39.000+08:00",
      "warehouses": [
        {
          "id": 1,
          "name": "第一提货点1",
          "business_time": "随时1",
          "address": "我去 我也不知道1",
          "longitude": "11.111",  #经度 有可能为空
          "latitude": "2.2222",  #纬度 有可能为空
          "tel": "111111",
          "content": "瞎编的1",
          "url": "http://www.baidu.com1",
          "created_at": "2015-10-16T16:36:43.000+08:00"
        }
      ]
    },
    {
      "id": 2,
      "name": "爸爸区",
      "created_at": "2015-10-16T11:03:05.000+08:00",
      "warehouses": []
    }
  ]
}
```

## 根据城市名称模糊查询
`GET /api/cities/search.json`  

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
| name | true | string | 城市名称 |

####返回示例

```json
{
  "id": 1,
  "name": "天津市",
  "created_at": "2015-10-16T11:00:41.000+08:00",
  "regions": [
    {
      "id": 1,
      "name": "奶奶区",
      "created_at": "2015-10-16T11:02:39.000+08:00",
      "warehouses": [
        {
          "id": 1,
          "name": "第一提货点1",
          "business_time": "随时1",
          "address": "我去 我也不知道1",
          "longitude": "11.111",  #经度 有可能为空
          "latitude": "2.2222",  #纬度 有可能为空
          "tel": "111111",
          "content": "瞎编的1",
          "url": "http://www.baidu.com1",
          "created_at": "2015-10-16T16:36:43.000+08:00"
        }
      ]
    },
    {
      "id": 2,
      "name": "爸爸区",
      "created_at": "2015-10-16T11:03:05.000+08:00",
      "warehouses": []
    }
  ]
}
```


## 首页
`GET /api/partitions.json`
##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|

##### 返回示例
```json
[
  {
    "id": 4,
    "name": "农场直达",
    "photo_url" : "http://101.200.197.162/uploads/asset/resource/19/8fd5780088d58aad4079e363fafb8070.jpg",
    "created_at": "2015-07-29T12:47:36.000+08:00",
    "goods": [
      {
        "id": 5,
        "name": "大果篮",
        "description": "大果篮",
        "price": "222.0",
        "unit": "个",
        "address": "产地",
        "photo_urls": [
          "http://localhost:3000/uploads/asset/resource/7/7eca9616477e061609ac5d5b9bcb5d6a.jpg"
        ],
        "index_photo_url": "http://101.200.197.162/uploads/asset/resource/33/dddd.png",
        "created_at": "2015-07-29T12:48:57.000+08:00",
        "updated_at": "2015-07-29T12:48:57.000+08:00"
      }
    ]
  },
  {
    "id": 5,
    "name": "新鲜热卖",
    "photo_url" : "http://101.200.197.162/uploads/asset/resource/19/8fd5780088d58aad4079e363fafb8070.jpg",
    "created_at": "2015-07-29T12:59:30.000+08:00",
    "goods": []
  }
]
```

## 首页更多
`GET /api/partitions/:id.json`    注意替换id
##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|

#####返回示例
```JSON
{
  "id": 2,
  "name": "批发专区",
  "photo_url": "http://101.200.197.162/uploads/asset/resource/107/____1___.png",
  "created_at": "2015-07-30T17:02:47.000+08:00",
  "goods": [
    {
      "id": 32,
      "name": "批发专区1",
      "description": "批发香蕉",
      "description_url": "http://101.200.197.162/api/goods/32/description",
      "price": "40.0",
      "unit": "斤",
      "address": "泰国",
      "photo_urls": [
        "http://101.200.197.162/uploads/asset/resource/137/____1___.png",
        "http://101.200.197.162/uploads/asset/resource/139/__4___.png",
        "http://101.200.197.162/uploads/asset/resource/140/__6___.png"
      ],
      "index_photo_url": "http://101.200.197.162/uploads/asset/resource/138/____1___.png",
      "created_at": "2015-09-20T11:25:13.000+08:00",
      "updated_at": "2015-09-20T11:25:13.000+08:00"
    },
    {
      "id": 30,
      "name": "批发专区3",
      "description": "批发专区3",
      "description_url": "http://101.200.197.162/api/goods/30/description",
      "price": "40.0",
      "unit": "个",
      "address": "郑州",
      "photo_urls": [
        "http://101.200.197.162/uploads/asset/resource/129/____3___.png",
        "http://101.200.197.162/uploads/asset/resource/130/____3___.png",
        "http://101.200.197.162/uploads/asset/resource/131/__4___.png"
      ],
      "cover_photo_url": "http://101.200.197.162/uploads/asset/resource/132/____3___.png",
      "index_photo_url": "http://101.200.197.162/uploads/asset/resource/132/____3___.png",
      "created_at": "2015-09-20T11:19:01.000+08:00",
      "updated_at": "2015-09-20T11:19:01.000+08:00"
    },
    {
      "id": 29,
      "name": "批发专区2",
      "description": "批发专区2",
      "description_url": "http://101.200.197.162/api/goods/29/description",
      "price": "20.0",
      "unit": "个",
      "address": "济南",
      "photo_urls": [
        "http://101.200.197.162/uploads/asset/resource/125/____2___.png",
        "http://101.200.197.162/uploads/asset/resource/126/____2___.png",
        "http://101.200.197.162/uploads/asset/resource/127/__2___.png"
      ],
      "cover_photo_url": "http://101.200.197.162/uploads/asset/resource/132/____3___.png",
      "index_photo_url": "http://101.200.197.162/uploads/asset/resource/128/____2___.png",
      "created_at": "2015-09-20T11:18:16.000+08:00",
      "updated_at": "2015-09-20T11:18:16.000+08:00"
    }
  ]
}
```


## 用户相关接口
#### 发送短信验证
`POST /api/user/send_verfiy_code.json`
##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
|mobile | true | String| 手机号 |

#####返回示例
```JSON
{
  "success": true,
  "data": {
    "send": "ok"
  }
}
```

#### 用户登录
`POST /api/user/login.json`
##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
|mobile | true | String| 手机号 |
|verfiy_code | true |String | 验证码 |

##### 返回示例
```json
{
  "mobile": "13888888888",
  "private_token": "f1a78264548b491b145eb7a4ebd058b2",
  "avatar_url": "http://localhost:3000/uploads/user/avatar/3/shapolang.jpg",
  "avatar_url_thumb": "http://localhost:3000/uploads/user/avatar/3/thumb_shapolang.jpg",
  "used_invite_code": false   #是否使用过邀请码
  "invite_code" : "021bsda219",
  "created_at": "2015-07-28T10:10:59.000+08:00"
}
```

####上传头像
`POST /api/user/upload_avatar.json`

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
|token | true | String| 用户唯一识别码 |
|avatar | true | File | 图片 |

#####返回示例
```json
{
  "mobile": "13888888888",
  "private_token": "f1a78264548b491b145eb7a4ebd058b2",
  "avatar_url": "http://localhost:3000/uploads/user/avatar/3/shapolang.jpg",
  "avatar_url_thumb": "http://localhost:3000/uploads/user/avatar/3/thumb_shapolang.jpg",
  "used_invite_code": false,   #是否使用过邀请码
  "invite_code" : "021bsda219",
  "created_at": "2015-07-28T10:10:59.000+08:00"
}
```

####使用邀请码
`POST /api/user/use_invite_code.json`

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
|token | true | String| 用户唯一识别码 |
|code | true | string | 邀请码 |

#####返回示例
```json
{
  "mobile": "13888888888",
  "private_token": "f1a78264548b491b145eb7a4ebd058b2",
  "avatar_url": "http://localhost:3000/uploads/user/avatar/3/shapolang.jpg",
  "avatar_url_thumb": "http://localhost:3000/uploads/user/avatar/3/thumb_shapolang.jpg",
  "used_invite_code": false,   #是否使用过邀请码
  "invite_code" : "021bsda219",
  "created_at": "2015-07-28T10:10:59.000+08:00"
}
```


####收货地址列表
`GET  /api/user_shippings.json`
##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
|token | true | String| 用户唯一识别码 |
#####返回示例
```json
[
  {
    "id": 4,
    "defaults": 1,
    "area": "远洋天地",
    "school": null,
    "address": "远洋天地69号楼",
    "name": "kyo",
    "mobile": "13628232321"
  }
]
```

####创建收获地址
`POST/api/user_shippings.json`

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
|token | true | String| 用户唯一识别码 |
|defaults | true | Integer| 是否为默认收获地址 1为默认 0为非默认地址 |
|area | false | String| 社区名称 |
|school | false | String| 学校名称 |
|address | true | String| 地址 |
|name | true | String| 收货人|
|mobile| true | String| 联系电话|



#####返回示例
```json
{
  "id": 2,
  "defaults": 1,
  "area": "北京市",
  "school": "市辖区",
  "address": "复兴门大街23号",
  "zip_code": null,
  "name": "张灿",
  "mobile": "13681448040"
}
```


####编辑收获地址
`POST /api/user_shippings/:id.json`  # 主要 id 是收货地址id 注意替换

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
|token | true | String| 用户唯一识别码 |
|defaults | true | Integer| 是否为默认收获地址 1为默认 0为非默认地址 |
|area | false | String| 社区名称 |
|school | false | String| 学校名称 |
|address | true | String| 地址 |
|name | true | String| 收货人|
|mobile| true | String| 联系电话|



#####返回示例
```json
{
  "id": 2,
  "defaults": 1,
  "area": "北京市",
  "school": "市辖区",
  "address": "复兴门大街23号",
  "zip_code": null,
  "name": "张灿",
  "mobile": "13681448040"
}
```


####删除收获地址
`POST /api/user_shippings/delete.json` 

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
|token | true | String| 用户唯一识别码 |
|id | true | Integer| 收货地址id |



#####返回示例
```json
{
  "id": 2,
  "defaults": 1,
  "area": "北京市",
  "school": "市辖区",
  "address": "复兴门大街23号",
  "zip_code": null,
  "name": "张灿",
  "mobile": "13681448040"
}
```

##分类

####分类列表
`GET /api/categories.json`

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|


#####返回示例
```json
[
  {
    "id": 3,
    "name": "苹果",
    "photo_url" : "http://101.200.197.162/uploads/asset/resource/19/8fd5780088d58aad4079e363fafb8070.jpg",
    "created_at": "2015-07-29T14:32:58.000+08:00",
    "goods": [
      {
        "id": 1,
        "name": "大苹果",
        "description": "大苹果大苹果大苹果大苹果大苹果大苹果大苹果",
        "price": "221.0",
        "unit": "个",
        "address": "产地",
        "photo_urls": [
          "http://localhost:3000/uploads/asset/resource/1/8fd5780088d58aad4079e363fafb8070.jpg",
          "http://localhost:3000/uploads/asset/resource/4/182d804056b7fe645f1609c941fd5c25.jpg"
        ],
      "cover_photo_url": "http://101.200.197.162/uploads/asset/resource/132/____3___.png",
        "index_photo_url": "http://101.200.197.162/uploads/asset/resource/33/dddd.png",
        "created_at": "2015-07-29T14:34:00.000+08:00",
        "updated_at": "2015-07-29T14:34:00.000+08:00"
      }
    ]
  },
  {
    "id": 4,
    "name": "香蕉",
    "photo_url" : "http://101.200.197.162/uploads/asset/resource/19/8fd5780088d58aad4079e363fafb8070.jpg",
    "created_at": "2015-07-29T14:33:01.000+08:00",
    "goods": []
  },
  {
    "id": 5,
    "name": "橘子",
    "photo_url" : "http://101.200.197.162/uploads/asset/resource/19/8fd5780088d58aad4079e363fafb8070.jpg",
    "created_at": "2015-07-29T14:33:08.000+08:00",
    "goods": []
  }
]
```

####分类详情
`GET /api/categories/:id.json`  注意:id为分类id 替换下就行 拼接起来

##### 参数

#####返回示例
```json
  {
    "id": 3,
    "name": "苹果",
    "photo_url" : "http://101.200.197.162/uploads/asset/resource/19/8fd5780088d58aad4079e363fafb8070.jpg",
    "created_at": "2015-07-29T14:32:58.000+08:00",
    "goods": [
      {
        "id": 1,
        "name": "大苹果",
        "description": "大苹果大苹果大苹果大苹果大苹果大苹果大苹果",
        "price": "221.0",
        "unit": "个",
        "address": "产地",
        "photo_urls": [
          "http://localhost:3000/uploads/asset/resource/1/8fd5780088d58aad4079e363fafb8070.jpg",
          "http://localhost:3000/uploads/asset/resource/4/182d804056b7fe645f1609c941fd5c25.jpg"
        ],
      "cover_photo_url": "http://101.200.197.162/uploads/asset/resource/132/____3___.png",
        "index_photo_url": "http://101.200.197.162/uploads/asset/resource/33/dddd.png",
        "created_at": "2015-07-29T14:34:00.000+08:00",
        "updated_at": "2015-07-29T14:34:00.000+08:00"
      }
    ]
  }
```


####商品列表
`GET /api/goods.json`

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
|category_id | true | String| 分类ID |
|by_sales | false | String| 按照销量排序  (只能为desc 或者 asc)  其他值都为不合法的  desc 是从大到小 asc是从小到大 |
|by_price | false | String| 按照价格排序  (只能为desc 或者 asc)  其他值都为不合法的  desc 是从大到小 asc是从小到大 

#####返回示例
```json
[
  {
    "id": 7,
    "name": "大香蕉",
    "description": "&nbsp;大香蕉大香蕉<br />",
    "description_url": "http://101.200.197.162/api/goods/7/description",
    "price": "23.0",
    "unit": "瓜",
    "address": "大西北",
    "photo_urls": [
      "http://101.200.197.162/uploads/asset/resource/19/8fd5780088d58aad4079e363fafb8070.jpg",
      "http://101.200.197.162/uploads/asset/resource/20/8f4a78922f9108878d9e7805b248a4b8.jpg",
      "http://101.200.197.162/uploads/asset/resource/21/1a8325b14919c3a65bf7d3a36492da5c.jpg",
      "http://101.200.197.162/uploads/asset/resource/22/11a8050154f108fcf5c155961f594002.jpg"
    ],
      "cover_photo_url": "http://101.200.197.162/uploads/asset/resource/132/____3___.png",
    "index_photo_url": "http://101.200.197.162/uploads/asset/resource/33/dddd.png",
    "created_at": "2015-08-10T17:13:10.000+08:00",
    "updated_at": "2015-08-10T17:13:10.000+08:00"
  },
  {
    "id": 6,
    "name": "大鸭梨",
    "description": "<span style=\"color:#222222;font-family:Menlo, monospace;font-size:16px;line-height:normal;background-color:#FFFFFF;\">http://101.200.197.162/uploads/asset/resource/11/11a8050154f108fcf5c155961f594002.jpg是的撒的撒的盛大的</span>",
    "description_url": "http://101.200.197.162/api/goods/6/description",
    "price": "23.0",
    "unit": "500g",
    "address": "南极",
    "photo_urls": [
      "http://101.200.197.162/uploads/asset/resource/15/shapolang.jpg",
      "http://101.200.197.162/uploads/asset/resource/16/dc3e4cf61745f508a90509d79e5f4521.jpeg",
      "http://101.200.197.162/uploads/asset/resource/17/959b3d7880d625824c3b64f9f7fb3055.jpg"
    ],
      "cover_photo_url": "http://101.200.197.162/uploads/asset/resource/132/____3___.png",
     "index_photo_url": "http://101.200.197.162/uploads/asset/resource/33/dddd.png",
    "created_at": "2015-08-10T17:04:03.000+08:00",
    "updated_at": "2015-08-10T17:11:08.000+08:00"
  }
]
```

#### 商品搜索
`GET  /api/goods/search.json`   
##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
|name | true | String| 产品名称 |

#####返回示例
```JSON
[
  {
    "id": 2,
    "name": "大苹果1",
    "description": "但我却地区我的确的确的确去",
    "description_url": "http://101.200.197.162/api/goods/2/description",
    "price": "21.0",
    "unit": "个",
    "address": "北京朝阳",
    "photo_urls": [
      "http://localhost:3000/uploads/asset/resource/3/shapolang.jpg"
    ],
      "cover_photo_url": "http://101.200.197.162/uploads/asset/resource/132/____3___.png",
    "index_photo_url": "http://101.200.197.162/uploads/asset/resource/33/dddd.png",
    "created_at": "2015-08-10T16:47:49.000+08:00",
    "updated_at": "2015-08-10T16:47:49.000+08:00"
  },
  {
    "id": 1,
    "name": "大西瓜1",
    "description": "的武器的期望",
    "description_url": "http://101.200.197.162/api/goods/1/description",
    "price": "12.0",
    "unit": "500g",
    "address": "庞各庄",
    "photo_urls": [
      "http://localhost:3000/uploads/asset/resource/2/shapolang.jpg"
    ],
      "cover_photo_url": "http://101.200.197.162/uploads/asset/resource/132/____3___.png",
    "index_photo_url": "http://101.200.197.162/uploads/asset/resource/33/dddd.png",
    "created_at": "2015-08-10T15:39:04.000+08:00",
    "updated_at": "2015-08-10T16:46:18.000+08:00"
  }
]
```

####商品详情 
`GET /api/goods/:id.json`  注意 id 替换成商品id

#####参数 无

#####返回示例 
```JSON
{
  "id": 6,
  "name": "大鸭梨",
  "description": "<span style=\"color:#222222;font-family:Menlo, monospace;font-size:16px;line-height:normal;background-color:#FFFFFF;\">http://101.200.197.162/uploads/asset/resource/11/11a8050154f108fcf5c155961f594002.jpg是的撒的撒的盛大的</span>",
  "description_url": "http://101.200.197.162/api/goods/6/description",
  "price": "23.0",
  "unit": "500g",
  "address": "南极",
  "photo_urls": [
    "http://101.200.197.162/uploads/asset/resource/15/shapolang.jpg",
    "http://101.200.197.162/uploads/asset/resource/16/dc3e4cf61745f508a90509d79e5f4521.jpeg",
    "http://101.200.197.162/uploads/asset/resource/17/959b3d7880d625824c3b64f9f7fb3055.jpg"
  ],
      "cover_photo_url": "http://101.200.197.162/uploads/asset/resource/132/____3___.png",
   "index_photo_url": "http://101.200.197.162/uploads/asset/resource/33/dddd.png",
  "created_at": "2015-08-10T17:04:03.000+08:00",
  "updated_at": "2015-08-10T17:11:08.000+08:00"
}
```


## 订单

### 订单状态分为4种 

##### pending： 未支付
##### paid ：已经支付
##### delivering ：配送中
##### finished ：已完成
#### 下单
` POST /api/orders.json `
##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
|token | true | String| 用户唯一识别码 |
|goods_info | true | String| 产品详情 为json格式的 例如  [{"good_id":1,"quantity":2},{"good_id":2,"quantity":3}]  good_id 为产品id  quantity为产品数量 |
|user_shipping_id | false | String| 收货地址id|
|warehouse_id | true | String| 提货点id |
|coupon_id | false | String| 优惠券id|

#####返回示例

``` JSON
{
  "id": 9,
  "user_id": 1,
  "order_no": "201508178001880314",
  "total_price": "87.0",
  "quantity": 5,
  "status": "pending",
  "cover_url": "http://localhost:3000/uploads/asset/resource/3/shapolang.jpg",
  "shipping": {
    "id": 4,
    "user_id": 1,
    "default": 1,
    "area": "远洋天地",
    "school": null,
    "address": "远洋天地69号楼",
    "name": "kyo",
    "mobile": "13628232321"
  },
  
  "warehouses": {
        
      "id": 1,
      "name": "第一提货点1",
      "business_time": "随时1",
      "address": "我去 我也不知道1",
      "content": "瞎编的1",
      "url": "http://www.baidu.com1",
      "created_at": "2015-10-16T16:36:43.000+08:00"
   },
  "coupon": null,
  "pick_up_code": null,
  "created_at": "2015-08-17T12:46:01.244+08:00",
  "goods": [
    {
      "id": 2,
      "name": "大苹果1",
      "description": "但我却地区我的确的确的确去",
      "description_url": "http://101.200.197.162/api/goods/2/description",
      "price": "21.0",
      "unit": "个",
      "address": "北京朝阳",
      "photo_urls": [
        "http://localhost:3000/uploads/asset/resource/3/shapolang.jpg"
      ],
      quantity: 2
    },
    {
      "id": 1,
      "name": "大西瓜1",
      "description": "的武器的期望",
      "description_url": "http://101.200.197.162/api/goods/1/description",
      "price": "12.0",
      "unit": "500g",
      "address": "庞各庄",
      "photo_urls": [
        "http://localhost:3000/uploads/asset/resource/2/shapolang.jpg"
      ],
      quantity: 3
    }
  ]
}
```


#### 订单 再来一份
`POST /api/orders/clone.json`
##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
|token | true | String| 用户唯一识别码 |
|order_no | true | String| 订单编号|
|warehouse_id| true | int | 提货点id |

#####返回示例
```JSON
{
  "id": 10,
  "user_id": 1,
  "order_no": "201510319149995674",
  "total_price": "87.0",
  "quantity": 5,
  "status": "pending",
  "cover_url": "http://localhost:3000/uploads/asset/resource/2/shapolang.jpg",
  "shipping": null,
  "warehouse": null,
  "pick_up_code": null,
  "coupon": null,
  "created_at": "2015-10-31T12:35:02.196+08:00",
  "goods": [
    {
      "id": 1,
      "name": "大西瓜1",
      "description": "的武器的期望",
      "price": "12.0",
      "unit": "500g",
      "address": "庞各庄",
      "photo_urls": [
        "http://localhost:3000/uploads/asset/resource/2/shapolang.jpg"
      ],
      "quantity": null
    },
    {
      "id": 2,
      "name": "大苹果1",
      "description": "但我却地区我的确的确的确去",
      "price": "21.0",
      "unit": "个",
      "address": "北京朝阳",
      "photo_urls": [
        "http://localhost:3000/uploads/asset/resource/3/shapolang.jpg"
      ],
      "quantity": null
    }
  ]
}
```


#### 订单列表

`GET /api/orders.json`
##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
|token | true | String| 用户唯一识别码 |
|status | false | String| 订单状态 用以筛选 pending 为未支付 paid 为已支付 delivering 为配送中  finished 为已完成|

##### 返回示例

``` JSON
[
  {
    "id": 9,
    "user_id": 1,
    "order_no": "201508178001880314",
    "total_price": "87.0",
    "quantity": 5,
    "status": "pending",
    "cover_url": "http://localhost:3000/uploads/asset/resource/3/shapolang.jpg",
    "shipping": {
      "id": 4,
      "user_id": 1,
      "default": 1,
      "area": "远洋天地",
      "school": null,
      "address": "远洋天地69号楼",
      "name": "kyo",
      "mobile": "13628232321"
    },
    "coupon": null,
  "pick_up_code": null,
    "created_at": "2015-08-17T12:46:01.000+08:00",
    "goods": [
      {
        "id": 2,
        "name": "大苹果1",
        "description": "但我却地区我的确的确的确去",
        "description_url": "http://101.200.197.162/api/goods/2/description",
        "price": "21.0",
        "unit": "个",
        "address": "北京朝阳",
        "photo_urls": [
          "http://localhost:3000/uploads/asset/resource/3/shapolang.jpg"
        ],
        quantity: 2
      },
      {
        "id": 1,
        "name": "大西瓜1",
        "description": "的武器的期望",
        "description_url": "http://101.200.197.162/api/goods/1/description",
        "price": "12.0",
        "unit": "500g",
        "address": "庞各庄",
        "photo_urls": [
          "http://localhost:3000/uploads/asset/resource/2/shapolang.jpg"
        ],
        quantity: 3
      }
    ]
  }
]
```

#### 订单详情 

`GET /api/orders/:id.json`  注意次数的:id 为订单id 请自动替换

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
| token | true | String| 用户唯一识别码 |

##### 返回示例
``` JSON
{
  "id": 9,
  "user_id": 1,
  "order_no": "201508178001880314",
  "total_price": "87.0",
  "quantity": 5,
  "status": "pending",
  "cover_url": "http://localhost:3000/uploads/asset/resource/3/shapolang.jpg",
  "shipping": {
    "id": 4,
    "user_id": 1,
    "default": 1,
    "area": "远洋天地",
    "school": null,
    "address": "远洋天地69号楼",
    "name": "kyo",
    "mobile": "13628232321"
  },
  "coupon": null,
  "pick_up_code": null,
  "created_at": "2015-08-17T12:46:01.000+08:00",
  "goods": [
    {
      "id": 2,
      "name": "大苹果1",
      "description": "但我却地区我的确的确的确去",
      "description_url": "http://101.200.197.162/api/goods/2/description",
      "price": "21.0",
      "unit": "个",
      "address": "北京朝阳",
      "photo_urls": [
        "http://localhost:3000/uploads/asset/resource/3/shapolang.jpg"
      ],
      quantity: 2
    },
    {
      "id": 1,
      "name": "大西瓜1",
      "description": "的武器的期望",
      "description_url": "http://101.200.197.162/api/goods/1/description",
      "price": "12.0",
      "unit": "500g",
      "address": "庞各庄",
      "photo_urls": [
        "http://localhost:3000/uploads/asset/resource/2/shapolang.jpg"
      ],
      quantity: 3
    }
  ]
}
```

#### 订单支付宝支付
`POST /api/orders/purchase.json`

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
| order_no | true | String| 订单编号 |
| coupon_id | false | Integer| 优惠券id |

##### 返回示例
``` JSON 
{
  "id": "201510105747811588",
  "user_id": 13,
  "payment_no": "201510105747811588",
  "subject": "订单支付",
  "original_amount": "40.0",
  "gateway": "alipay",
  "alipay_mobile_securitypay": "service=\"mobile.securitypay.pay\"&_input_charset=\"utf-8\"&partner=\"2088021807444912\"&seller_id=\"2088021807444912\"&payment_type=\"1\"&out_trade_no=\"20150401000-0001\"&notify_url=\"http://101.200.197.162/api/notify/alipay\"&subject=\"subject\"&total_fee=\"0.01\"&body=\"test\"&sign=\"xLKk%2BOoKrskmQYlSpJpM0XpFpeweTL%2FLqULRal0kNfI5so1jjy%2B19JJwHBxuiywUNCqC3qNxzFLNG%2FOtMCOMQ4qgfZgIlRPTSh1LBDivM0cu6Nfk3wjeLZTtc%2F2u%2FlVJa11CV4dUE9wU4YWJUTaYl2t3ywkrmvdvwR8HAReP30E%3D\"&sign_type=\"RSA\""
}
```

#### 订单微信支付
`POST /api/orders/wechat_purchase.json`

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
| order_no | true | String| 订单编号 |
| coupon_id | false | Integer| 优惠券id |

##### 返回示例
``` JSON 
{
  "id": "201510152747423789",
  "user_id": 7,
  "payment_no": "201510152747423789",
  "subject": "订单支付",
  "original_amount": "174.0",
  "gateway": "wechat",
  "wechat_mobile_securitypay": {
    "appid": "wxe37d6944e2b3f8ab",
    "partnerid": "1274100101",
    "package": "Sign=WXPay",
    "timestamp": "1444901309",
    "prepayid": "wx20151015172828875f699b900683757604",
    "noncestr": "e9sdRFT5mhr7SHqy",
    "sign": "B6EE862528C1E4E972FEEC5095B8E377"
  }
}
```

####优惠券列表
`GET /api/coupons.json`
##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
| token | true | String| 用户唯一识别码 |

#####返回示例
```JSON
[
  {
    "id": 8,
    "name": "吃饭了",
    "price": "20.0",
    "start_at": "2015-09-09T10:00:00.000+08:00",
    "expired_at": "2015-09-10T10:00:00.000+08:00",
    "created_at": "2015-09-07T16:41:34.000+08:00",
    "updated_at": "2015-09-07T16:41:34.000+08:00"
  },
  {
    "id": 8,
    "name": "吃饭了",
    "price": "20.0",
    "start_at": "2015-09-09T10:00:00.000+08:00",
    "expired_at": "2015-09-10T10:00:00.000+08:00",
    "created_at": "2015-09-07T16:41:34.000+08:00",
    "updated_at": "2015-09-07T16:41:34.000+08:00"
  }
]
```


#### 热搜关键词

`GET  /api/goods/hot_keywords.json`

#####参数  无

##### 返回示例
```JSON
[
  '大西瓜',
  '大苹果'
]
```


####广告列表
`GET /api/posters.json`

##### 参数 无

##### 返回示例

```JSON
[
  {
    "id": 4,
    "photo_url": "http://localhost:3000/uploads/poster_asset/resource/17/middle_WB10101815_4.jpg",
    "good_id": 1,
    "created_at": "2015-09-08T16:13:39.000+08:00",
    "updated_at": "2015-09-08T16:13:39.000+08:00",
    "good": {
      "id": 1,
      "name": "大西瓜1",
      "description": "的武器的期望",
      "description_url": "http://101.200.197.162/api/goods/1/description",
      "price": "12.0",
      "unit": "500g",
      "address": "庞各庄",
      "photo_urls": [
        "http://localhost:3000/uploads/asset/resource/2/shapolang.jpg"
      ],
      "cover_photo_url": "http://101.200.197.162/uploads/asset/resource/132/____3___.png",
      "index_photo_url": "http://101.200.197.162/uploads/asset/resource/33/dddd.png",
      "created_at": "2015-08-10T15:39:04.000+08:00",
      "updated_at": "2015-08-10T16:46:18.000+08:00"
    }
  }
]
```