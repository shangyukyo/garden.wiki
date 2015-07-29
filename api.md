# 接口错误返回信息为 
`
{
  error: '错误信息'
}
`

##城市列表
`GET  /api/cities`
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
`GET /api/cities/:id` 注意里面的:id 为城市id  替换就行了  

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
`POST /api/user/login`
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
`POST /api/user/upload_avatar`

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

####获取中国省市区列表
`GET /api/user_shippings/lu`

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
|token | true | String| 用户唯一识别码 |

#####返回示例
```json
[
  {
    "id": 1,
    "name": "北京市",
    "cities": [
      {
        "id": 1,
        "name": "市辖区",
        "regions": [
          {
            "id": 1,
            "name": "东城区"
          },
          {
            "id": 2,
            "name": "西城区"
          },
          {
            "id": 3,
            "name": "崇文区"
          },
          {
            "id": 4,
            "name": "宣武区"
          },
          {
            "id": 5,
            "name": "朝阳区"
          },
          {
            "id": 6,
            "name": "丰台区"
          },
          {
            "id": 7,
            "name": "石景山区"
          },
          {
            "id": 8,
            "name": "海淀区"
          },
          {
            "id": 9,
            "name": "门头沟区"
          },
          {
            "id": 10,
            "name": "房山区"
          },
          {
            "id": 11,
            "name": "通州区"
          },
          {
            "id": 12,
            "name": "顺义区"
          },
          {
            "id": 13,
            "name": "昌平区"
          },
          {
            "id": 14,
            "name": "大兴区"
          },
          {
            "id": 15,
            "name": "怀柔区"
          },
          {
            "id": 16,
            "name": "平谷区"
          }
        ]
      },
      {
        "id": 2,
        "name": "县",
        "regions": [
          {
            "id": 17,
            "name": "密云县"
          },
          {
            "id": 18,
            "name": "延庆县"
          }
        ]
      }
    ]
  }
]
```

####创建收获地址
`POST/api/user_shippings`

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
|token | true | String| 用户唯一识别码 |
|default | true | Integer| 是否为默认收获地址 1为默认 0为非默认地址 |
|province | true | String| 省 |
|city | true | String| 市 |
|region| true | String| 区 |
|address | true | String| 地址 |
|zip_code | false | String | 邮编 |
|name | true | String| 收货人|
|mobile| true | String| 联系电话|



#####返回示例
```json
{
  "id": 2,
  "default": 1,
  "province": "北京市",
  "city": "市辖区",
  "region": "东城区",
  "address": "复兴门大街23号",
  "zip_code": null,
  "name": "张灿",
  "mobile": "13681448040"
}
```

##分类

####分类列表
`GET /api/categories`

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|


#####返回示例
```json
[
  {
    "id": 5,
    "name": "夏季水果",
    "created_at": "2015-07-27T14:28:33.000+08:00",
    "goods": []
  },
  {
    "id": 4,
    "name": "春季水果",
    "created_at": "2015-07-27T14:28:29.000+08:00",
    "goods": [
      {
        "id": 1,
        "name": "大苹果",
        "description": "<img src=\"/assets/kindeditor/plugins/emoticons/images/10.gif\" border=\"0\" alt=\"\" />大苹果",
        "created_at": "2015-07-27T14:29:03.000+08:00",
        "updated_at": "2015-07-28T09:47:41.000+08:00",
        "good_specs": [
          {
            "id": 1,
            "name": "大苹果1号",
            "description": null,
            "price": "10.0",
            "photo_urls": [
              "http://localhost:3000/uploads/asset/resource/47/shapolang.jpg",
              "http://localhost:3000/uploads/asset/resource/48/zhuluoji.jpg"
            ],
            "created_at": "2015-07-27T20:33:47.000+08:00",
            "updated_at": "2015-07-27T20:33:47.000+08:00"
          }
        ]
      }
    ]
  },
  {
    "id": 3,
    "name": "冬季水果",
    "created_at": "2015-07-27T14:28:22.000+08:00",
    "goods": []
  },
  {
    "id": 2,
    "name": "秋季水果",
    "created_at": "2015-07-27T14:28:17.000+08:00",
    "goods": [
      {
        "id": 1,
        "name": "大苹果",
        "description": "<img src=\"/assets/kindeditor/plugins/emoticons/images/10.gif\" border=\"0\" alt=\"\" />大苹果",
        "created_at": "2015-07-27T14:29:03.000+08:00",
        "updated_at": "2015-07-28T09:47:41.000+08:00",
        "good_specs": [
          {
            "id": 1,
            "name": "大苹果1号",
            "description": null,
            "price": "10.0",
            "photo_urls": [
              "http://localhost:3000/uploads/asset/resource/47/shapolang.jpg",
              "http://localhost:3000/uploads/asset/resource/48/zhuluoji.jpg"
            ],
            "created_at": "2015-07-27T20:33:47.000+08:00",
            "updated_at": "2015-07-27T20:33:47.000+08:00"
          }
        ]
      }
    ]
  },
  {
    "id": 1,
    "name": "全部",
    "created_at": "2015-07-27T14:28:10.000+08:00",
    "goods": [
      {
        "id": 1,
        "name": "大苹果",
        "description": "<img src=\"/assets/kindeditor/plugins/emoticons/images/10.gif\" border=\"0\" alt=\"\" />大苹果",
        "created_at": "2015-07-27T14:29:03.000+08:00",
        "updated_at": "2015-07-28T09:47:41.000+08:00",
        "good_specs": [
          {
            "id": 1,
            "name": "大苹果1号",
            "description": null,
            "price": "10.0",
            "photo_urls": [
              "http://localhost:3000/uploads/asset/resource/47/shapolang.jpg",
              "http://localhost:3000/uploads/asset/resource/48/zhuluoji.jpg"
            ],
            "created_at": "2015-07-27T20:33:47.000+08:00",
            "updated_at": "2015-07-27T20:33:47.000+08:00"
          }
        ]
      }
    ]
  }
]
```

####分类详情
`GET /api/categories`

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
|id | true | String| 分类ID |

#####返回示例
```json
{
  "id": 1,
  "name": "全部",
  "created_at": "2015-07-27T14:28:10.000+08:00",
  "goods": [
    {
      "id": 1,
      "name": "大苹果",
      "description": "<img src=\"/assets/kindeditor/plugins/emoticons/images/10.gif\" border=\"0\" alt=\"\" />大苹果",
      "created_at": "2015-07-27T14:29:03.000+08:00",
      "updated_at": "2015-07-28T09:47:41.000+08:00",
      "good_specs": [
        {
          "id": 1,
          "name": "大苹果1号",
          "description": null,
          "price": "10.0",
          "photo_urls": [
            "http://localhost:3000/uploads/asset/resource/47/shapolang.jpg",
            "http://localhost:3000/uploads/asset/resource/48/zhuluoji.jpg"
          ],
          "created_at": "2015-07-27T20:33:47.000+08:00",
          "updated_at": "2015-07-27T20:33:47.000+08:00"
        }
      ]
    }
  ]
}
```


####商品列表
`GET /api/goods`

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
|category_id | true | String| 分类ID |

#####返回示例
```json
[
  {
  "id": 1,
  "name": "大苹果",
  "description": "<img src=\"/assets/kindeditor/plugins/emoticons/images/10.gif\" border=\"0\" alt=\"\" />大苹果",
  "created_at": "2015-07-27T14:29:03.000+08:00",
  "updated_at": "2015-07-28T09:47:41.000+08:00",
  "good_specs": [
    {
      "id": 1,
      "name": "大苹果1号",
      "description": null,
      "price": "10.0",
      "photo_urls": [
        "http://localhost:3000/uploads/asset/resource/47/shapolang.jpg",
        "http://localhost:3000/uploads/asset/resource/48/zhuluoji.jpg"
      ],
      "created_at": "2015-07-27T20:33:47.000+08:00",
      "updated_at": "2015-07-27T20:33:47.000+08:00"
    }
  ]
  }
]
```

