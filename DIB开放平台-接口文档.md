# DIB开放平台 接口文档v1

## 接口约定

### 接口地址前缀  
https://open.dib.gg/v1/

### 返回值
说明返回值格式，每一个接口都是如下格式的返回值：
```
{
    "code": 0,
    "msg": "操作成功",
    "data": {}
}
```
### 签名算法sign
sign=md5(items属性的key:value字典排序拼接+ak+当前时间戳)

如果items为空sign=md5(ak+当前时间戳)

举例说明：
```json
{"steamuid":76561198098383554,"items":[{"E030603":1}],"sign":"7183e99ce3202c19397447cbfaa826d7","time":1542856855,"flag_code":"201811260213124"}
```
### header请求
每个接口请求头都需要传入 Authorization
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>Authorization</td>
<td>true</td>
<td>string</td>
<td>用户的ak值,放在请求header头</td>
</tr>
</tbody>
</table>

### body参数
统一为json字符串

## 接口列表

## 1. 分类、装备信息
### 接口地址
/get_info
### 接口方法
POST
### body示例

```json
{"steamuid":5464664,"sign":"8fbae105d6cbfe751e4356853c4dbb8e","time":1547210177}
```

### 返回字段说明
<table>
<thead>
<tr>
<th>参数名称</th>
<th>数据类型</th>
<th>描述</th>
<th>示例</th>
</tr>
</thead>
<tbody>
<tr>
<td>type_info</td>
<td>array</td>
<td>类型信息</td>
<td></td>
</tr>
<tr>
<td>id</td>
<td>int</td>
<td>类型id</td>
<td>6</td>
</tr>
<tr>
<td>parent_id</td>
<td>int</td>
<td>父类id</td>
<td>0为大类</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>分类名称</td>
<td>匕首</td>
</tr>
<tr>
<td>level</td>
<td>string</td>
<td>装备等级</td>
<td>1</td>
</tr>
<tr>
<td>price</td>
<td>int</td>
<td>参考价格￥</td>
<td>100</td>
</tr>

<tr>
<td>intro</td>
<td>string</td>
<td>说明</td>
<td></td>
</tr>

<tr>
<td>level_info</td>
<td>array</td>
<td>级别信息</td>
<td></td>
</tr>

<tr>
<td>level</td>
<td>int</td>
<td>级别</td>
<td></td>
</tr>

<tr>
<td>name</td>
<td>array</td>
<td>级别名称</td>
<td></td>
</tr>

</tbody>
</table>  

**返回值示例**
<pre><code>

{
    "code": 0,
    "data": {
        "type_info": [
            {
                "id": 1,
                "parent_id": 0,
                "name": "Dagger",
                "price": "0.00",
                "image": "http://static-gg.624game.com/equips/types/dagger.png",
                "intro": ""
            },
            {
                "id": 2,
                "parent_id": 0,
                "name": "Rifle",
                "price": "0.00",
                "image": "http://static-gg.624game.com/equips/types/rifle.png",
                "intro": ""
            },
            {
                "id": 5,
                "parent_id": 0,
                "name": "Heavy",
                "price": "0.00",
                "image": "http://static-gg.624game.com/equips/types/heavy.png",
                "intro": ""
            },
        ],
        "level_info": [
            {
                "level": 1,
                "name": "Rough"
            },
            {
                "level": 2,
                "name": "Nomal"
            },
        ]
    },
    "msg": "请求成功"
}

</code></pre>



## 2. 获取用户资产
### 接口地址
/get_account
### 接口方法
POST
### 请求参数

<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>steamuid</td>
<td>true</td>
<td>string</td>
<td>用户的steamuid</td>
</tr>

</tbody>
</table>

### body示例
```json
{"steamuid":5464664,"sign":"8fbae105d6cbfe751e4356853c4dbb8e","time":1547210177}
```
### 返回字段说明
<table>
<thead>
<tr>
<th>参数名称</th>
<th>数据类型</th>
<th>描述</th>
<th>示例</th>
</tr>
</thead>
<tbody>
<tr>
<td>equip_type_id</td>
<td>string</td>
<td>装备类型id</td>
<td>6</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>装备名称</td>
<td>M4A1</td>
</tr>
<tr>
<td>level</td>
<td>string</td>
<td>装备等级</td>
<td>1</td>
</tr>
<tr>
<td>point</td>
<td>int</td>
<td>单件可换积分</td>
<td>100</td>
</tr>

<tr>
<td>price</td>
<td>float</td>
<td>价格</td>
<td>100</td>
</tr>

<tr>
<td>img_url</td>
<td>string</td>
<td>装备图片</td>
<td>123.jpg</td>
</tr>



</tbody>
</table>  

**返回值示例**
<pre><code>
{
    "code": 0,
    "data": [
        {
            "id": 1,
            "name": "沙漠之鹰",
            "price": "45.00",
            "type_id": 6,
            "level": 1,
            "num": 1,
            "image": "/equips/pistol_desert_eagle3.png",
            "intro": "这是一把粗糙的沙漠之鹰，暂无任何配件。",
        },
        {
            "id": 2,
            "name": "沙漠之鹰",
            "price": "86.63",
            "type_id": 6,
            "level": 2,
            "num": 1,
            "image": "/equips/pistol_desert_eagle3.png",
            "intro": "这是一把普通的沙漠之鹰，加上瞄具的它，能够使射击更精准。",
        },
        {
            "id": 14,
            "name": "AKM",
            "price": "159.80",
            "type_id": 11,
            "level": 2,
            "num": 1,
            "image": "/equips/rifle_AK4.png",
            "intro": "这是一把普通的AKM，加上瞄具的它，能够使射击更精准。",
        }
    ],
    "msg": "请求成功"
}
</code></pre>

## 3. 发起一笔交易

### 接口地址
/push_transaction
### 接口方法
POST
### 请求参数

<p>body参数:</p>
<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>from</td>
<td>true</td>
<td>string</td>
<td>提供方steamuid</td>
</tr>
<tr>
<td>to</td>
<td>true</td>
<td>string</td>
<td>接收方steamuid</td>
</tr>
<tr>
<td>items</td>
<td>true</td>
<td>string</td>
<td>要索要的装备信息，E开头,数字前两位为装备大类 之后两位为装备小类，最后两位是装备等级,冒号后面为装备的数量<br>
flag_code:订单标识码，当订单成功或失败，用于回调验证
</td>
</tr>
</tbody>
</table>

### 请求举例
```json
{"from":76561198098383554,"to":76661198098383554,"items":[{"E030603":1}],"sign":"7183e99ce3202c19397447cbfaa826d7","time":1542856855}
```
### 返回字段说明
<table>
<thead>
<tr>
<th>参数名称</th>
<th>数据类型</th>
<th>描述</th>
<th>示例</th>
</tr>
</thead>
<tbody>
<tr>
<td>order_no</td>
<td>string</td>
<td>交易单号</td>
<td>201686692135</td>
</tr>
</table>

**返回值示例**
<pre><code>
{
    "code": 0,
    "data": {
        "order_no":201686692135
    },
    "msg": "操作成功"
}
</code></pre>

## 4. 获取交易状态
### 接口地址
/get_status
### 接口方法
POST
### 请求参数

<table>
<thead>
<tr>
<th>参数名称</th>
<th>是否必须</th>
<th>类型</th>
<th>描述</th>
</tr>
</thead>
<tbody>
<tr>
<td>order_no</td>
<td>true</td>
<td>string</td>
<td>交易单号</td>
</tr>
</tbody>
</table>

### 请求举例
<code>{"order_no":5975656932144756,"sign":"26df4f065ddc819ed6a3ab2b2a626e80","time":1542451069}</code>

### 返回字段说明
<table>
<thead>
<tr>
<th>参数名称</th>
<th>数据类型</th>
<th>描述</th>
<th>示例</th>
</tr>
</thead>
<tbody>
<tr>
<td>status</td>
<td>int</td>
<td>订单状态(0进行中1已完成-1已拒绝)</td>
<td>1</td>
</tr>
</tbody>
</table>

**返回值示例**
<pre><code>
{
    "code": 0,
    "data": {
        "status": 0
    },
    "msg": "操作成功"
}
</code></pre>


## 错误码说明
返回值中如果code不为0，则请求存在错误，具体错误信息见msg说明