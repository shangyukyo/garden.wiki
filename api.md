# 接口错误返回信息为 
`
{
  error: '错误信息'
}
`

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

