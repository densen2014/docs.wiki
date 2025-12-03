**API说明:**

tips:
如果id包含 / 这种类似特殊符号要转义, 比如 / 为 %2F

[Demo](https://github.com/densen2014/docs/tree/main/MPDemoConsole)

### 1. 联系客服获取

densenID

### 2. 获取 api token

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

### 3. 获取商品列表

使用token获取商品资料, 缓存5分钟. 意思是5分钟内都是同一份数据.降低客户数据主机压力

https://mp.app1.es/api/getProduct/{densenID}/{token}

或

https://mp.app1.es/api/getProduct?id={densenID}&token={token}


返回格式 json
1. message: 附带信息,错误信息
2. expiration: 数据过期时间
3. items: 商品列表

```
{
    "expiration": "2025-03-12T11:50:47.2024497",
    "items": [
        {
            "productID": 6,
            "userCode": "1",
            "barCode": "9002490100070",
            "productName": "红牛",
            "unitsInStock": 81,
            "pricePurchase": 0,
            "unitPrice": 0.0100,
            "unitPrice2": 0.0100,
            "unitPrice3": 0.0100,
            "unitPrice4": 0.0100,
            "unitPrice5": 0.0100,
            "unitPrice6": 0.0100,
            "unitPrice7": 0.0100,
            "unitPrice8": 0.0100, 
            "tax": 0.21,
            "discount": 0,
            "lastModify": "2025-03-12",
            "storageLocation": "二楼走廊A",
            "quantityPerUnit": 12,
            "quantityPerUnit2nd": 240,
            "marketingNO": "Normal"
        },
        {
            "productID": 4,
            "userCode": "18",
            "barCode": "8410412490061",
            "productName": "太阳油",
            "unitsInStock": 61,
            "pricePurchase": 0.0000,
            "unitPrice": 10.0000,
            "unitPrice2": 0.0100,
            "unitPrice3": 0.0100,
            "unitPrice4": 0.0100,
            "unitPrice5": 0.0100,
            "unitPrice6": 0.0100,
            "unitPrice7": 0.0100,
            "unitPrice8": 0.0100, 
            "tax": 0.21,
            "discount": 0
        }
    ]
}
```

字段说明

最新版直接参考链接

https://mp.app1.es/api/help

https://mp.app1.es/api/getProduct/Field

<span class='m3'>
        <div class='card' style='margin-left: 0px;'> <!-- 缩进嵌套表格 -->
            <div class='card-header bg-primary text-white'>
                <h5 class='mb-0'>ProductsApi 商品属性说明</h5>
            </div>
            <div class='card-body'>
                <table class='table table-bordered table-striped'>
                        <tr><td>字段名</td><td>说明</td><td>数据类型</td></tr><tr><td>MarketingNO</td><td>状态</td><td>商品状态</td></tr><tr><td>LastModify</td><td>编辑日期</td><td>String</td></tr><tr><td>StorageLocation</td><td>存放位置</td><td>String</td></tr><tr><td>ProductID</td><td>ID</td><td>Int32</td></tr><tr><td>UserCode</td><td>编号</td><td>String</td></tr><tr><td>BarCode</td><td>条码</td><td>String</td></tr><tr><td>ProductName</td><td>名称</td><td>String</td></tr><tr><td>UnitsInStock</td><td>库存</td><td>Double?</td></tr><tr><td>PricePurchase</td><td>进价</td><td>Decimal?</td></tr><tr><td>UnitPrice</td><td>售价</td><td>Decimal</td></tr><tr><td>Tax</td><td>税%</td><td>Single?</td></tr><tr><td>Discount</td><td>折扣</td><td>Int32</td></tr><tr><td>Quantity</td><td>数量</td><td>Int32</td></tr><tr><td>ProductNameIn</td><td>名称</td><td>String</td></tr><tr><td>UnitPriceIn</td><td>售价</td><td>Int32?</td></tr><tr><td>DiscountIn</td><td>折扣</td><td>Int32?</td></tr><tr><td>Inventory</td><td>数量</td><td>Int32?</td></tr><tr><td>QuantityPerUnit</td><td>小包</td><td>Int32</td></tr><tr><td>QuantityPerUnit2nd</td><td>大包</td><td>Int32</td></tr><tr><td>UnitsOnPurchase</td><td>进货量</td><td>Double?</td></tr>
                </table>
            </div>
        </div></span><span class='m3'>
    <div class='card mt-4'>
        <div class='card-header bg-secondary text-white'>
            <h5 class='mb-0'>JSON 示例</h5>
        </div>
        <div class='card-body'>
            <pre class='bg-light p-3'>{
  &quot;productID&quot;: 0,
  &quot;userCode&quot;: &quot;001&quot;,
  &quot;barCode&quot;: &quot;001&quot;,
  &quot;productName&quot;: &quot;阿香婆 人头牛马炸酱面&quot;,
  &quot;unitsInStock&quot;: 0,
  &quot;pricePurchase&quot;: 0,
  &quot;unitPrice&quot;: 10.99,
  &quot;tax&quot;: null,
  &quot;discount&quot;: 0,
  &quot;quantity&quot;: 1,
  &quot;productNameIn&quot;: null,
  &quot;unitPriceIn&quot;: null,
  &quot;discountIn&quot;: null,
  &quot;inventory&quot;: null,
  &quot;unitsOnPurchase&quot;: 0,
  &quot;lastModify&quot;: null,
  &quot;storageLocation&quot;: null,
  &quot;quantityPerUnit&quot;: 1,
  &quot;quantityPerUnit2nd&quot;: 1,
  &quot;marketingNO&quot;: &quot;Normal&quot;
}</pre>
        </div>
    </div></span><hr/>

```
QuantityPerUnit: 小包
QuantityPerUnit2nd: 大包
MarketingNO: 状态
LastModify: 编辑日期
StorageLocation: 存放位置
ProductID: ID
UserCode: 编号
BarCode: 条码
ProductName: 名称
UnitsInStock: 库存
PricePurchase: 进价
UnitPrice: 售价
UnitPrice2: 售价2
UnitPrice3: 售价3
UnitPrice4: 售价4
UnitPrice5: 售价5
UnitPrice6: 售价6
UnitPrice7: 售价7
UnitPrice8: 售价8
Tax: 税%
Discount: 折扣
```


### 4. 查询商品

https://mp.app1.es/api/getProduct/{densenID}/{token}/{barcode}

或

https://mp.app1.es/api/getProduct?id={densenID}&token={token}&barcode={barcode} 

可选参数

- take 获取商品记录
- skip 跳过商品记录

https://mp.app1.es/api/getProduct?id={densenID}&token={token}&barcode={barcode}&take={take}&skip={skip}

返回格式 json (同上)

### 5. 盘点库存

https://mp.app1.es/api/changeQuantity/{densenID}/{int:token}/{barcode}/{int:quantity}

参数

- densenID 数据点ID
- token 令牌
- barcode 商品条码
- quantity 盘点后的库存

返回信息

- 商品不存在
- 数量未改变
- 数量不合法
- 进货成功 添加数量 xxx **添加数量=现有库存-盘点后的库存**
- 进货失败 计划添加数量 xxx

### 6. 添加商品 POST

https://mp.app1.es/api/addProduct/{densenID}/{int:token}

Body json 格式提交 item

https://mp.app1.es/api/help

<span class='m3'>
        <div class='card' style='margin-left: 0px;'> <!-- 缩进嵌套表格 -->
            <div class='card-header bg-primary text-white'>
                <h5 class='mb-0'>item 商品添加/编辑属性说明</h5>
            </div>
            <div class='card-body'>
                <table class='table table-bordered table-striped'>
                        <tr><td>字段名</td><td>说明</td><td>数据类型</td></tr><tr><td>UserCode</td><td>编号</td><td>String</td></tr><tr><td>BarCode</td><td>条码</td><td>String</td></tr><tr><td>ProductName</td><td>名称</td><td>String</td></tr><tr><td>PricePurchase</td><td>进价</td><td>Decimal?</td></tr><tr><td>UnitPrice</td><td>售价</td><td>Decimal</td></tr><tr><td>Tax</td><td>税%</td><td>Single?</td></tr><tr><td>Discount</td><td>折扣</td><td>Int32</td></tr><tr><td>QuantityPerUnit</td><td>小包</td><td>Int32</td></tr><tr><td>QuantityPerUnit2nd</td><td>大包</td><td>Int32</td></tr>
                </table>
            </div>
        </div></span><span class='m3'>
    <div class='card mt-4'>
        <div class='card-header bg-secondary text-white'>
            <h5 class='mb-0'>JSON 示例</h5>
        </div>
        <div class='card-body'>
            <pre class='bg-light p-3'>{
  &quot;userCode&quot;: &quot;001&quot;,
  &quot;barCode&quot;: &quot;001&quot;,
  &quot;productName&quot;: &quot;阿香婆 人头牛马炸酱面&quot;,
  &quot;pricePurchase&quot;: 0,
  &quot;unitPrice&quot;: 10.99,
  &quot;unitPrice2&quot;: 10.99,
  &quot;unitPrice3&quot;: 10.99,
  &quot;unitPrice4&quot;: 10.99,
  &quot;unitPrice5&quot;: 10.99,
  &quot;unitPrice6&quot;: 10.99,
  &quot;unitPrice7&quot;: 10.99,
  &quot;unitPrice8&quot;: 10.99,
  &quot;tax&quot;: null,
  &quot;discount&quot;: 0,
  &quot;quantityPerUnit&quot;: 1,
  &quot;quantityPerUnit2nd&quot;: 1
}</pre>
        </div>
    </div></span><hr/>

### 7. 编辑商品 POST

https://mp.app1.es/api/updateProduct/{densenID}/{int:token}

Body json 格式提交 item, 当 ProductID 不提交, 系统会根据 BarCode 关联商品更新资料

价格2-价格8为可选(可空,非必须提交)字段.

https://mp.app1.es/api/help

<span class='m3'>
        <div class='card' style='margin-left: 0px;'> <!-- 缩进嵌套表格 -->
            <div class='card-header bg-primary text-white'>
                <h5 class='mb-0'>ProductUpdateDto 商品添加/编辑属性说明</h5>
            </div>
            <div class='card-body'>
                <table class='table table-bordered table-striped'>
                        <tr><td>字段名</td><td>说明</td><td>数据类型</td></tr><tr><td>ProductID</td><td>ID</td><td>Int32</td></tr><tr><td>UserCode</td><td>编号</td><td>String</td></tr><tr><td>BarCode</td><td>条码</td><td>String</td></tr><tr><td>ProductName</td><td>名称</td><td>String</td></tr><tr><td>PricePurchase</td><td>进价</td><td>Decimal?</td></tr><tr><td>UnitPrice</td><td>售价</td><td>Decimal</td></tr><tr><td>Tax</td><td>税%</td><td>Single?</td></tr><tr><td>Discount</td><td>折扣</td><td>Int32</td></tr><tr><td>QuantityPerUnit</td><td>小包</td><td>Int32</td></tr><tr><td>QuantityPerUnit2nd</td><td>大包</td><td>Int32</td></tr>
                </table>
            </div>
        </div></span><span class='m3'>
    <div class='card mt-4'>
        <div class='card-header bg-secondary text-white'>
            <h5 class='mb-0'>JSON 示例</h5>
        </div>
        <div class='card-body'>
            <pre class='bg-light p-3'>{
  &quot;productID&quot;: 0,
  &quot;userCode&quot;: &quot;001&quot;,
  &quot;barCode&quot;: &quot;001&quot;,
  &quot;productName&quot;: &quot;阿香婆 人头牛马炸酱面&quot;,
  &quot;pricePurchase&quot;: 0,
  &quot;unitPrice&quot;: 10.99,
  &quot;unitPrice2&quot;: 10.99,
  &quot;unitPrice3&quot;: 10.99,
  &quot;unitPrice4&quot;: 10.99,
  &quot;unitPrice5&quot;: 10.99,
  &quot;unitPrice6&quot;: 10.99,
  &quot;unitPrice7&quot;: 10.99,
  &quot;unitPrice8&quot;: 10.99,
  &quot;tax&quot;: null,
  &quot;discount&quot;: 0,
  &quot;quantityPerUnit&quot;: 1,
  &quot;quantityPerUnit2nd&quot;: 1
}</pre>
        </div>
    </div></span><hr/>