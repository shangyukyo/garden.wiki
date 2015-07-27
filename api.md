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
  "success": true,
  "data": {
    "id": 2,
    "mobile": "1322222222",
    "avatar": {
      "url": "/assets/avatar-d742b58e78346ed20a33e0b803d9f0f82982e74e2acc6a9c11dce8858f2d4e01.png",
      "thumb": {
        "url": "/assets/avatar-d742b58e78346ed20a33e0b803d9f0f82982e74e2acc6a9c11dce8858f2d4e01.png"
      }
    },
    "private_token": "fc93dd42aeccaf93bec9dfba49816e77",
    "ext": null,
    "created_at": "2015-07-27T17:32:32.825+08:00",
    "updated_at": "2015-07-27T17:32:32.825+08:00",
    "deleted_at": null
  }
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
  "success": true,
  "data": {
    "id": 2,
    "mobile": "1322222222",
    "avatar": {
      "url": "http://localhost/uploads/user/avatar/2/shapolang.jpg",
      "thumb": {
        "url": "http://localhost/uploads/user/avatar/2/thumb_shapolang.jpg"
      }
    },
    "private_token": "fc93dd42aeccaf93bec9dfba49816e77",
    "ext": null,
    "created_at": "2015-07-27T17:32:32.000+08:00",
    "updated_at": "2015-07-27T17:34:11.067+08:00",
    "deleted_at": null
  }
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
{
  "success": true,
  "data": [
    {
      "category": {
        "id": 5,
        "name": "夏季水果",
        "ext": null,
        "created_at": "2015-07-27T14:28:33.000+08:00",
        "updated_at": "2015-07-27T14:28:33.000+08:00",
        "deleted_at": null
      },
      "goods": []
    },
    {
      "category": {
        "id": 4,
        "name": "春季水果",
        "ext": null,
        "created_at": "2015-07-27T14:28:29.000+08:00",
        "updated_at": "2015-07-27T14:28:29.000+08:00",
        "deleted_at": null
      },
      "goods": []
    },
    {
      "category": {
        "id": 3,
        "name": "冬季水果",
        "ext": null,
        "created_at": "2015-07-27T14:28:22.000+08:00",
        "updated_at": "2015-07-27T14:28:22.000+08:00",
        "deleted_at": null
      },
      "goods": []
    },
    {
      "category": {
        "id": 2,
        "name": "秋季水果",
        "ext": null,
        "created_at": "2015-07-27T14:28:17.000+08:00",
        "updated_at": "2015-07-27T14:28:17.000+08:00",
        "deleted_at": null
      },
      "goods": []
    },
    {
      "category": {
        "id": 1,
        "name": "全部",
        "ext": null,
        "created_at": "2015-07-27T14:28:10.000+08:00",
        "updated_at": "2015-07-27T14:28:10.000+08:00",
        "deleted_at": null
      },
      "goods": []
    }
  ]
}
```

####分类列表
`GET /api/categories`

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
|id | true | String| 分类ID |

#####返回示例
```json
{
  "success": true,
  "data": {
    "category": {
      "id": 1,
      "name": "全部",
      "ext": null,
      "created_at": "2015-07-27T14:28:10.000+08:00",
      "updated_at": "2015-07-27T14:28:10.000+08:00",
      "deleted_at": null
    },
    "goods": []
  }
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
{
  "success": true,
  "data": []
}
```


