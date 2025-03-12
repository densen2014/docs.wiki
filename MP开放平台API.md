**API说明:**

### 获取 api token

https://mp.app1.es/api/getProduct?id=thisisasamplekey

返回一串数字token, 例如 1080384599

token有效期截至到当前自然月,或者api更新版本等原因也会导致需要重新获取.

当api返回token时,需要把token重新附加到api进行查询

返回格式 json
1. message: 附带信息,错误信息
2. token: 查询令牌 
```
{
    "message": "new token", 
    "token": 1080384599
}
```

### 使用token获取商品资料, 缓存5分钟. 意思是5分钟内都是同一份数据.降低客户数据主机压力

https://mp.app1.es/api/getProduct?id=thisisasamplekey&token=1080384599

返回格式 json
1. message: 附带信息,错误信息
2. expiration: 数据过期时间
3. items: 商品列表

```
{
    "message": null,
    "expiration": "2025-03-12T00:47:56.1501146",
    "items": [
        {
            "productID": 6,
            "userCode": "1",
            "barCode": "1",
            "productName": "ProductName_4441",
            "unitsInStock": -1,
            "pricePurchase": 1.0000,
            "unitPrice": 1.0000,
            "tax": 0.18,
            "discount": 0
        },
        {
            "productID": 19,
            "userCode": "8480000282644",
            "barCode": "8480000282644",
            "productName": "Fake redbull",
            "unitsInStock": 0,
            "pricePurchase": 0.0000,
            "unitPrice": 1.9900,
            "tax": 0.21,
            "discount": 0
        }
    ]
}
```