**API说明:**

### 联系客服获取

densenID

### 获取 api token

https://mp.app1.es/api/getProduct/{densenID}

或

https://mp.app1.es/api/getProduct?id={densenID}


返回一串数字token, 例如 1080384599

token有效期截至到当前自然月,或者api更新版本等原因也会导致需要重新获取.

当api返回token时,需要把token重新附加到api进行查询

返回格式 json
1. message: 附带信息,错误信息
2. token: 查询令牌 
```
{
    "message": "new token",
    "token": 838140214
}
```

### 使用token获取商品资料, 缓存5分钟. 意思是5分钟内都是同一份数据.降低客户数据主机压力

https://mp.app1.es/api/getProduct/{densenID}/{token}

或

https://mp.app1.es/api/getProduct?id={densenID}&token={token}


返回格式 json
1. message: 附带信息,错误信息
2. expiration: 数据过期时间
3. items: 商品列表

```
{
    "Message": null,
    "Expiration": "2025-03-12T01:42:04.1773223",
    "Items": [
        {
            "ProductID": 6,
            "UserCode": "1",
            "BarCode": "9002490100070",
            "ProductName": "红牛",
            "UnitsInStock": 81,
            "PricePurchase": 1.0000,
            "UnitPrice": 0.0100,
            "Tax": 0.21,
            "Discount": 0
        },
        {
            "ProductID": 10,
            "UserCode": "5",
            "BarCode": "8410128160319",
            "ProductName": "矿泉水 Bezoya",
            "UnitsInStock": 100,
            "PricePurchase": 5.0000,
            "UnitPrice": 5.0000,
            "Tax": 0.21,
            "Discount": 0
        }
    ]
}
```


#### 查询商品

https://mp.app1.es/api/getProduct/{densenID}/{token}/{barcode}

或

https://mp.app1.es/api/getProduct?id={densenID}&token={token}&barcode={barcode} 

可选参数

- take 获取商品记录
- skip 跳过商品记录

https://mp.app1.es/api/getProduct?id={densenID}&token={token}&barcode={barcode}&take={take}&skip={skip}

返回格式 json (同上)
