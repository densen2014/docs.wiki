## IBEE 相关说明

**含糖饮料税 “IBEE”（Impost de Begudes Ensucrades Envasades）**

1. 客户资料页 => 附加功能 => [*]启用IBEE
2. 商品资料页 => 重量, 例如 late cola 填写 0.33
3. 商品资料页 => 价格8 (IBEE/kg), 例如 late cola 填写 0.04
4. 自定义发票报表格式 => 23.打印价格8 (IBEE)
5. 解压复制专用格式到报表文件夹 `Order\A4-Factura` 
[Factura2013.zip](https://github.com/densen2014/docs/files/10702947/Factura2013.zip) 图1
6. 可选输入代码解锁专用IBEE报表. 图2,图3

# 图1
![image](https://user-images.githubusercontent.com/8428709/217978777-2212407d-2789-413d-83f4-3d1cd59cd808.png)

# 图2
![image](https://user-images.githubusercontent.com/8428709/217979303-6ca86343-2654-4128-8ae4-524d1ed16157.png)

# 图3
![image](https://user-images.githubusercontent.com/8428709/217979345-a8b75ea0-8ff0-47bf-af95-c2896233fe99.png)


## 浓酒/空箱相关说明

[浓酒_空箱.zip](https://github.com/densen2014/POS/files/10798917/_.zip)

![image](https://user-images.githubusercontent.com/8428709/220489612-d3df7b8b-9f01-4773-a598-456cc45507f7.png)

![image](https://user-images.githubusercontent.com/8428709/220489909-6c86236b-e1b8-440b-9fd9-95de4b0db610.png)

### 使用步骤:

**1.打开商品, 设置,使用新商品编辑界面**
![空箱设置](https://user-images.githubusercontent.com/8428709/96616119-78a6ed00-1302-11eb-8613-d8456f0d9060.gif)

**2.添加/编辑商品, 重量选项卡, 勾选浓酒或者空箱,或者两者都勾. 其中,计算浓酒公式为计算unidades, 计算空箱为unidades/包装数.**

![浓酒设置](https://user-images.githubusercontent.com/8428709/96616121-793f8380-1302-11eb-8b15-6c82435bf874.gif)

**3.编辑rdlc文件,添加相应的字段**

> 右键空白区域,选择参数Properties, 选择Parameteres选项卡,左上角Add按钮点击, Name和Prompt都输入同样的名称, 添加 _StrongWine_ 和 _EmptyBox_ 参数, **注意:Allow null和Allow blank也勾起**:点ok保存

> 复制包数统计单元格, 粘贴4次, 双击Value分别改为 _Total de botellas_ 和 _=Parameters!StrongWine.Value_ , 
_Total de Caja_ 和 _=Parameters!EmptyBox.Value_

![编辑rdlc文件-添加相应的字段](https://user-images.githubusercontent.com/8428709/96616944-45189280-1303-11eb-9fa7-6bc8e29e6e2b.gif)

[Albaran2013带浓酒和空箱.zip](https://github.com/densen2014/POS/files/5410146/Albaran2013.zip)

4.设置发票和订单格式, 24和25设置项目打勾,按应用
![设置发票和订单格式](https://user-images.githubusercontent.com/8428709/96617693-3383ba80-1304-11eb-98e2-eebea023d166.gif)

5.销售
![浓酒空箱打印](https://user-images.githubusercontent.com/8428709/96616120-793f8380-1302-11eb-9123-0c9832ca64f1.gif)

6.查询空箱
![查询空箱](https://user-images.githubusercontent.com/8428709/96616117-780e5680-1302-11eb-811d-adb09a21e4a9.gif)

