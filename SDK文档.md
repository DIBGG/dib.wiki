# composer接口SDK封装
SDK for DIB-An open, reliable and decentralized gaming-items platform

## Usage

基本使用:

```php
<?php
use dib\DIB;;

//用户accesstoken
$ak='dfsfdfg2332';

$dib=new DIB($ak);

//1、获取某用户名下装备信息,$steamuid要索要人的steamuid
$steamuid="45646312465312";
$res=$dib->getUserEquips($steamuid);


//2、获取分类列表
$res=$dib->EquipType($parent_id);

//3、获取级别列表
$res=$dib->EquipLeve();

//4、主动向某用户索取装备
//items:要索要的装备信息，键为E开头,数字前两位为装备大类 之后两位为装备小类，最后两位是装备等级,值为装备的数量
//flag_code:订单标识码，当订单成功或失败，用于回调验证
$items=[
    "E030603"=>1,
    "E030602"=>2
    ];
$flag_code=46335321;
$res=$dib->askForEquips($steamuid,$items,$flag_code);

//5、获取某用户名下装备信息
$res=$dib->presentEquips($steamuid,$items,$flag_code);

//6、查询订单信息
$res=$dib->queryOrderStatus($flag_code);

