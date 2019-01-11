# DIB.GG 接口文档v1

## 接口约定

### 接口地址前缀  
https://open.dib.gg/v1/api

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

## 1. GG平台装备分类信息
### 接口地址
/equip/type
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
<td>parent_id</td>
<td>false</td>
<td>string</td>
<td>上级分类id，默认0</td>
</tr>
</tbody>
</table>

### 请求举例

```json
{"steamuid":5464664,"parent_id": 0,"sign":"8fbae105d6cbfe751e4356853c4dbb8e","time":1547210177}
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
<td>id</td>
<td>int</td>
<td>类型id</td>
<td>6</td>
</tr>
<tr>
<td>parent_id</td>
<td>int</td>
<td>父类id</td>
<td>0为大类其他为二级子类</td>
</tr>
<tr>
<td>name</td>
<td>string</td>
<td>分类名称</td>
<td>匕首</td>
</tr>
<tr>
<td>en_name</td>
<td>string</td>
<td>分类英文名称</td>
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
<td>中文说明</td>
<td></td>
</tr>

<tr>
<td>intro_en</td>
<td>string</td>
<td>英文说明</td>
<td></td>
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
            "parent_id": 0,
            "name": "匕首",
            "en_name": "Dagger",
            "price": "0.00",
            "image": "equips/types/dagger.png",
            "intro": "",
            "intro_en": ""
        },
        {
            "id": 2,
            "parent_id": 0,
            "name": "步枪",
            "en_name": "Rifle",
            "price": "0.00",
            "image": "equips/types/rifle.png",
            "intro": "",
            "intro_en": ""
        },
        {
            "id": 5,
            "parent_id": 0,
            "name": "重型",
            "en_name": "Heavy",
            "price": "0.00",
            "image": "equips/types/heavy.png",
            "intro": "",
            "intro_en": ""
        }
    ],
    "msg": "请求成功"
}

</code></pre>


## 2. 装备级别
### 接口地址
/equip/level
### 接口方法
POST
### 请求参数

无

### 请求举例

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
<td>id</td>
<td>int</td>
<td>级别值</td>
<td>1</td>
</tr>
<tr>
<td>level_name</td>
<td>string</td>
<td>分类名称</td>
<td>粗糙</td>
</tr>
<tr>
<td>level_en_name</td>
<td>string</td>
<td>英文分类名称</td>
<td>Rough</td>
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
            "level_name": "粗糙",
            "level_en_name": "Rough"
        },
        {
            "id": 2,
            "level_name": "普通",
            "level_en_name": "Nomal"
        },
        {
            "id": 3,
            "level_name": "优秀",
            "level_en_name": "Uncommon"
        },
        {
            "id": 4,
            "level_name": "精良",
            "level_en_name": "Rare"
        },
        {
            "id": 5,
            "level_name": "史诗",
            "level_en_name": "Epic"
        },
        {
            "id": 6,
            "level_name": "传说",
            "level_en_name": "Legendary"
        }
    ],
    "msg": "请求成功"
}

</code></pre>



## 3. 获取某用户名下装备信息
### 接口地址
/user/equips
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
<td>要索要人的steamuid</td>
</tr>

<tr>
<td>page</td>
<td>int</td>
<td>页码</td>
<td>1</td>
</tr>

<tr>
<td>per_page</td>
<td>int</td>
<td>每页多少条</td>
<td>10</td>
</tr>
</tbody>
</table>

### 请求举例
```json
{"steamuid":5464664,"page": 1,"per_page": 1,"sign":"8fbae105d6cbfe751e4356853c4dbb8e","time":1547210177}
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
    "data": {
        "data": [
            {
                "id": 1,
                "name": "沙漠之鹰",
                "en_name": "Desert eagle\r\n",
                "price": "45.00",
                "type_id": 6,
                "level": 1,
                "num": 1,
                "image": "/equips/pistol_desert_eagle3.png",
                "images": "equips/pistol_desert_eagle1.png",
                "intro": "这是一把粗糙的沙漠之鹰，暂无任何配件。",
                "en_intro": "This is a rough Desert Hawk without any accessories."
            },
            {
                "id": 2,
                "name": "沙漠之鹰",
                "en_name": "Desert eagle\r\n",
                "price": "86.63",
                "type_id": 6,
                "level": 2,
                "num": 1,
                "image": "/equips/pistol_desert_eagle3.png",
                "images": "equips/pistol_desert_eagle2.png",
                "intro": "这是一把普通的沙漠之鹰，加上瞄具的它，能够使射击更精准。",
                "en_intro": "This is an ordinary desert hawk, with its sights, it can make shooting more accurate."
            },
            {
                "id": 14,
                "name": "AKM",
                "en_name": "AKM",
                "price": "159.80",
                "type_id": 11,
                "level": 2,
                "num": 1,
                "image": "/equips/rifle_AK4.png",
                "images": "equips/rifle_AK2.png",
                "intro": "这是一把普通的AKM，加上瞄具的它，能够使射击更精准。",
                "en_intro": "This is an ordinary AKM, with a sight, it can make shooting more accurate."
            }
        ],
        "total": 30
    },
    "msg": "请求成功"
}
</code></pre>

## 4. 主动向某用户索取装备

### 接口地址
/askFor/equips
### 接口方法
POST
### 请求参数

<p>body请求:</p>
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
<td>items</td>
<td>true</td>
<td>string</td>
<td>要索要的装备信息，E开头,数字前两位为装备大类 之后两位为装备小类，最后两位是装备等级,冒号后面为装备的数量<br>
flag_code:订单标识码，当订单成功或失败，用于回调验证
</td>
</tr>
<tr>
<td>flag_code</td>
<td>true</td>
<td>string</td>
<td>标识码，成功或失败，用于回调验证,方便查询状态
</td>
</tr>
</tbody>
</table>

### 请求举例
```json
{"steamuid":76561198098383554,"items":[{"E030603":1}],"sign":"7183e99ce3202c19397447cbfaa826d7","time":1542856855,"flag_code":"123"}
```
### 返回字段说明


**返回值示例**
<pre><code>
{
    "code": 0,
    "data": {},
    "msg": "操作成功"
}
</code></pre>

## 5. 主动向某用户赠送装备

### 接口地址
/present/equips
### 接口方法
POST
### 请求参数

<p>body请求:</p>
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
<td>items</td>
<td>true</td>
<td>string</td>
<td>要索要的装备信息，E开头,数字前两位为装备大类 之后两位为装备小类，最后两位是装备等级,冒号后面为装备的数量<br>
flag_code:订单标识码，当订单成功或失败，用于回调验证
</td>
</tr>
<tr>
<td>flag_code</td>
<td>true</td>
<td>string</td>
<td>标识码，成功或失败，用于回调验证,方便查询状态
</td>
</tr>
</tbody>
</table>

### 请求举例
```json
{"steamuid":76561198098383554,"items":[{"E030603":1}],"sign":"7183e99ce3202c19397447cbfaa826d7","time":1542856855,"flag_code":"123"}
```

### 返回字段说明

**返回值示例**
<pre><code>
{
    "code": 0,
    "data": {},
    "msg": "操作成功"
}
</code></pre>  

## 4. 获取订单状态
### 接口地址
/query/order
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
<td>flag_code</td>
<td>true</td>
<td>string</td>
<td>flag_code： 要查看的订单标识</td>
</tr>
</tbody>
</table>

### 请求举例
<code>{"flag_code":5975656932144756,"sign":"26df4f065ddc819ed6a3ab2b2a626e80","time":1542451069}</code>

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