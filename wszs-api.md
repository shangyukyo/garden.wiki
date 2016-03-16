# HOST: 114.215.149.11

# 接口错误返回信息为 
`
{
  error: '错误信息'
}
`

##用户登录接口
`post  /api/users/login`
##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
| email | true| string | 邮箱 |
| password | false| string |密码 |

##### 返回示例
```
{
  "private_id": "32a8dcf5898dfcb90e5dcd977891c60e",
  "email": "sdzc10141@163.com",
  "mobile": "",
  "created_at": "2016-03-16T02:03:14.000Z",
  "updated_at": "2016-03-16T02:03:14.000Z"
}
```

## 用户注册接口
`POST  /api/users`

##### 参数
| Key | Required | Type | Description  |
| :-: |:-:| :-:|:-:|
| email | true | string | 邮箱 |
|mobile | false | string |手机号|
|password | true | string |密码|
|password_confirmation | true | string |确认密码|


####返回示例

```json
{
  "private_id": "846cd580448f08947a89dab6d1c8e0e6",
  "email": "abc@test.com",
  "mobile": "",
  "created_at": "2016-03-16T03:47:41.567Z",
  "updated_at": "2016-03-16T03:47:41.567Z"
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
