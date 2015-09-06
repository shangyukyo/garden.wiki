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
[
  {
    "id": 4,
    "name": "天津市",
    "created_at": "2015-07-29T13:56:30.000+08:00",
    "areas": [
      {
        "id": 4,
        "name": "远洋天地",
        "created_at": "2015-07-29T14:10:27.000+08:00"
      }
    ],
    "schools": [
      {
        "id": 2,
        "name": "师范小学",
        "created_at": "2015-07-29T14:01:22.000+08:00"
      }
    ]
  },
  {
    "id": 5,
    "name": "北京市",
    "created_at": "2015-07-29T13:56:34.000+08:00",
    "areas": [
      {
        "id": 3,
        "name": "小关北里",
        "created_at": "2015-07-29T13:54:59.000+08:00"
      }
    ],
    "schools": [
      {
        "id": 3,
        "name": "北京大学",
        "created_at": "2015-07-29T14:09:10.000+08:00"
      },
      {
        "id": 4,
        "name": "北京大学",
        "created_at": "2015-07-29T14:09:25.000+08:00"
      }
    ]
  }
]
```

## 单一城市查询
`GET /api/cities/:id.json` 注意里面的:id 为城市id  替换就行了  

####返回示例

areas 节点为社区列表
schools 节点为学校列表

```json
{
  "id": 4,
  "name": "天津市",
  "created_at": "2015-07-29T13:56:30.000+08:00",
  "areas": [
    {
      "id": 4,
      "name": "远洋天地",
      "created_at": "2015-07-29T14:10:27.000+08:00"
    }
  ],
  "schools": [
    {
      "id": 2,
      "name": "师范小学",
      "created_at": "2015-07-29T14:01:22.000+08:00"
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

areas 节点为社区列表
schools 节点为学校列表

```json
{
  "id": 4,
  "name": "天津市",
  "created_at": "2015-07-31T15:24:50.000+08:00",
  "areas": [
    {
      "id": 2,
      "name": "河东小区",
      "created_at": "2015-07-31T15:28:11.000+08:00"
    },
    {
      "id": 4,
      "name": "南开区",
      "created_at": "2015-07-31T15:29:04.000+08:00"
    }
  ],
  "schools": [
    {
      "id": 1,
      "name": "天津师范大学",
      "created_at": "2015-07-31T15:26:08.000+08:00"
    },
    {
      "id": 2,
      "name": "天津南开大学",
      "created_at": "2015-07-31T15:26:26.000+08:00"
    },
    {
      "id": 4,
      "name": "清华大家",
      "created_at": "2015-07-31T15:27:01.000+08:00"
    }
  ]
}
```


## 首页
`GET /api/partitions`
##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|

##### 返回示例
```json
[
  {
    "id": 4,
    "name": "农场直达",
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
        "created_at": "2015-07-29T12:48:57.000+08:00",
        "updated_at": "2015-07-29T12:48:57.000+08:00"
      }
    ]
  },
  {
    "id": 5,
    "name": "新鲜热卖",
    "created_at": "2015-07-29T12:59:30.000+08:00",
    "goods": []
  }
]
```
## 用户相关接口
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
        "created_at": "2015-07-29T14:34:00.000+08:00",
        "updated_at": "2015-07-29T14:34:00.000+08:00"
      }
    ]
  },
  {
    "id": 4,
    "name": "香蕉",
    "created_at": "2015-07-29T14:33:01.000+08:00",
    "goods": []
  },
  {
    "id": 5,
    "name": "橘子",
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
    "created_at": "2015-08-10T15:39:04.000+08:00",
    "updated_at": "2015-08-10T16:46:18.000+08:00"
  }
]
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
|user_shipping_id | true | String| 收货地址id|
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
  "coupon": null,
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
        "created_at": "2015-08-10T15:39:04.000+08:00",
        "updated_at": "2015-08-10T16:46:18.000+08:00"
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

#### 订单列表

`GET /api/orders.json`

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
| token | true | String| 用户唯一识别码 |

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
    "created_at": "2015-08-17T12:46:01.000+08:00",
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
        "quantity": 2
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
        "quantity": 3
      }
    ]
  },
  {
    "id": 8,
    "user_id": 1,
    "order_no": "201508178045878405",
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
    "created_at": "2015-08-17T12:44:41.000+08:00",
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
        "quantity": 2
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
        "quantity": 3
      }
    ]
  },
  {
    "id": 7,
    "user_id": 1,
    "order_no": "201508176194544136",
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
    "created_at": "2015-08-17T11:24:18.000+08:00",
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
        "quantity": 2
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
        "quantity": 3
      }
    ]
  },
  {
    "id": 6,
    "user_id": 1,
    "order_no": "201508179214739501",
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
    "created_at": "2015-08-17T11:23:33.000+08:00",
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
        "quantity": 2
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
        "quantity": 3
      }
    ]
  }
]
```