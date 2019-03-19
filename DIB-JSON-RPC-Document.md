# DIB (Digit Items on Blockchain) JSON-RPC Doc v1

## Preparation Work

1. Rigist an account on https://www.dib.sg；
2. Apply an AccessKey to reading public data;
3. Create your own key pair;

Your key pair is similar to ethereum account, you can use [this tools](https://github.com/MyEtherWallet/VanityEth) to create an account(private key and public key).

## API Explained

### API HOST

*https://api.dib.sg/v1/*

### API Format Explained
All api this JSON-RPC 2.0 format，so the request header `Content-Type` is `application/json`, and the body is json object：

```
{"jsonrpc":"2.0","method":"API_NAME","params":[],"id":1}
```

response content format: 

```json
{
  "jsonrpc":"2.0",
  "id":1,
  "result":{}
}
```


### API Authorization

All the request MUST add an `Authorization` Header, the value is the `AccessKey` you previously applied for.

### Curl Examples Explained

The curl options below might return a response where the api complains about the content type, this is because the --data option sets the content type to `application/x-www-form-urlencoded` . If you get content type error, manually set the header by placing -H "Content-Type: application/json" at the start of the call.

The examples also do not include the API `HOST` combination which must be the last argument given to curl.

## JSON-RPC methods


#### getItemsInfo

Returns a list contains all items detail info and supply info

##### Parameters
none

##### Returns

- `array` - list of Item objects with following params

  - `code`: three bytes of item type code start with `E`, first bytes means top type of the items, second bytes means sub type of the items and the last byte is current items level.
  - `name`: `DATA` - item name.
  - `image`: `DATA` - item type of detail images.
  - `intro`: `DATA`, short introduce of the item.
  - `sub_items`: `DATA`, sub item types list.
  - `max_level`: `QUANTITY` max levels the items can upgrade.
  - `total_supply`: `QUANTITY`, current total supply of this items.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"getItemTypes","params":[],"id":1}'

// Result
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": [
    {
        "code": "E010000",
        "name": "Dagger",
        "image": "https://static-gg.624game.com/equips/types/dagger.png",
        "intro": "introduce in english",
        "sub_items": [{
            "code": "E010100",
            "name": "Claw Dagger",
            "image": "https://static-gg.624game.com/equips/types/dagger.png",
            "intro": "Claw Dagger",
            "max_level": 3,
            "sub_levels": [{
                "code": "E010101",
                "name": "Claw Dagger Level 1",
                "image": "https://static-gg.624game.com/equips/types/dagger.png",
                "intro": "rusty claw dagger",
                "total_supply": 300,
            }]
        }],
    }
  ]
}
```

***

#### getAccountBySteamUID

Returns the dib wallet account for the given steam user

##### Parameters

`uid` - steam open uid

##### Returns

`hex` - user wallet/account address

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"getAccountBySteamUID","params":["123"],"id":1}'

// Result
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": "0x88d60210d5c690d7191957246706d1658157340e"
}
```

***

#### getBalance

Returns the item balance for the given user

##### Parameters

`account` - user account

##### Returns

`array` - item balance object list or an empty array

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"getBalance","params":["0x88d60210d5c690d7191957246706d1658157340e"],"id":1}'

// Result
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": [
    {
        "code": "E010101",
        "balance": 4000,
    },
    {
        "code": "E010102",
        "balance": 4000,
    }
  ]
}
```

***

#### sendRawTransaction

send a signed transaction, send items to user or pull items from others

##### Parameters

- The Action object
  - `action`: `DATA`, set to 'transfer' when you are sending items to others or 'transferFrom' when you wish pull items from someone .
  - `from`: `DATA`, 20 Bytes - The address the transaction is from.
  - `to`: `DATA`, 20 Bytes - The address the transaction is directed to.
  - `item_code`: `DATA`  - a list of item code to transfer.
  - `item_value`: `QUANTITY`  - a list of item num to transfer, the value MUST keep the same order of `item_code`.

```
actionData = {
	"action": "transfer",
	"from": "0x88d60210d5c690d7191957246706d1658157340e",
	"to": "0x88d60210d5c690d7191957246706d1658157340f",
	"item_code":  [
		"E020401",
		"E030304",
	],
	"item_value": [
		"1",
		"2"
	]
}
```

-  The Transaction object
  - `nonce`: `QUANTITY`, random value, can be micro timestamp.
  - `to`: `DATA`, 12 Bytes - fixed value 'dib.contract'.
  - `data`: `DATA`  - rlp encode value of an action object.
  - `v`: `DATA`  - recovery param of Secp256k1 signature.
  - `r`: `DATA`  - R value of Secp256k1 signature.
  - `s`: `DATA`  - S value of Secp256k1 signature.

```js
params: [{
   "nonce": "0x12",
   "to": "dib.contract",
   "data": "0xd46e8dd67c5d32be8d46e8dd67c5d32be8058bb8eb970870f072448eb970870f072"
}]
```

-  Signature
    - rlp encode the `nonce`,`to`,`data` fileds in transaction object
    - use your account private key and `secp256k1` algorithm to get signature
    
- Raw Transaction Data
    - raw transaction data is rlp encode of signed transaction object

##### Returns

`DATA`, 32 Bytes - the transaction hash, or the zero hash if the transaction is not yet available.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"sendRawTransaction","params":["0x88d60210d5c690d7191957"],"id":1}'

// Result
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": "0xa0f7ad19eefe473f4830ceb0ae9b4d5b779710ef414a7191aad977c209d4faa7"
}
```

***

#### getTransactionByHash

query the transaction info by hash

##### Parameters

1. `DATA`, 32 Bytes - hash of a transaction

```js
params: [
   "0x88df016429689c079f3b2f6ad39fa052532c56795b733da78a91ebe6a713944b"
]
```
or
```js
params: [
   "0x88df016429689c079f3b2f6ad39fa052532c56795b733da78a91ebe6a713944b",
   "0x88df016429689c079f3b2f6ad39fa052532c56795b733da78a91ebe6a713944b",
   "0x88df016429689c079f3b2f6ad39fa052532c56795b733da78a91ebe6a713944b"
]
```
##### Returns

`object` - transaction info
`logs`   - Judge the transaction status  through the value empty or "rejected"、"confirmed"

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"getTransactionByHash","params":["0xa0f7ad19eefe473f4830ceb0ae9b4d5b779710ef414a7191aad977c209d4faa7"], "id":1}'

// Result
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": {
        "from": "0xa331e3af29f2855dcc3ad74d4ad54c773778b3ac",
        "hash": "0xa0f7ad19eefe473f4830ceb0ae9b4d5b779710ef414a7191aad977c209d4faa7",
        "data": "0xa9059cbb000000000000000000000000fa4b5be3f2f84f56703c42eb22142744e95a2c5800000000000000000000000000000000000000000000003c1096c1907cd00000",
        "nonce": "0x3",
        "r": "0x8dbebde4ef2c9f5f9b6ad8e0e09acd6e7b8357b50cacfea806ce42daeef33a09",
        "s": "0x61d47a98065d3170500a61e26f30fcf14a4bc99bba9545ace2b229def347b941",
        "to": "dib.contract",
        "v": "0x25",
        "status": 1,
        "logs": ['0x636f6e6669726d6564'],
  }
}
```
or
```
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": [
          {
            "hash": "0xa0f7ad19eefe473f4830ceb0ae9b4d5b779710ef414a7191aad977c209d4faa7",
            "logs": ['0x636f6e6669726d6564'],
          },
          {
            "hash": "0xa0f7ad19eefe473f4830ceb0ae9b4d5b779710ef414a7191aad977c209d4faa7",
            "logs": ['0x636f6e6669726d6564'],
          },
          {
            "hash": "0xa0f7ad19eefe473f4830ceb0ae9b4d5b779710ef414a7191aad977c209d4faa7",
            "logs": ['0x636f6e6669726d6564'],
          },
        ]
}
```
***


#### The callback notifications

When the transaction status changes, will take the initiative to post the data to the specified url
Please contact us configure the url for your project

##### Parameters

```
{
        "from": "0xa331e3af29f2855dcc3ad74d4ad54c773778b3ac",
        "hash": "0xa0f7ad19eefe473f4830ceb0ae9b4d5b779710ef414a7191aad977c209d4faa7",
        "data": "0xa9059cbb00000000000000fa4b5be3f2f84f56703c42eb22142744e95a2c58000000000000000000003c1096c1907cd00000",
        "nonce": "0x3",
        "r": "0x8dbebde4ef2c9f5f9b6ad8e0e09acd6e7b8357b50cacfea806ce42daeef33a09",
        "s": "0x61d47a98065d3170500a61e26f30fcf14a4bc99bba9545ace2b229def347b941",
        "to": "dib.contract",
        "v": "0x25",
        "status": 1,
        "logs": ['0x636f6e6669726d6564'],
  }
```


## getTransactionByNonce
filter transactions for a given wallet address and nonce

**Parameters**
DATA, 20 Bytes - wallet address.
QUANTITY - The nonce value.

params: [
   "0x88d60210d5c690d7191957246706d1658157340e",
   "0x5c8e4dfb"
]

**Returns**
transaction objects from given nonce
array max size: 100

**Example**

```
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"getTransactionByNonce","params":["0x88d60210d5c690d7191957246706d1658157340e", "0x5c8e4dfb"], "id":1}'

// Result
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": [{
        "from": "0xa331e3af29f2855dcc3ad74d4ad54c773778b3ac",
        "hash": "0xa0f7ad19eefe473f4830ceb0ae9b4d5b779710ef414a7191aad977c209d4faa7",
        "data": "0xa9059cbb000000000000000000000000fa4b5be3f2f84f56703c42eb22142744e95a2c5800000000000000000000000000000000000000000000003c1096c1907cd00000",
        "nonce": "0x5c8e4dfb",
        "r": "0x8dbebde4ef2c9f5f9b6ad8e0e09acd6e7b8357b50cacfea806ce42daeef33a09",
        "s": "0x61d47a98065d3170500a61e26f30fcf14a4bc99bba9545ace2b229def347b941",
        "to": "dib.contract",
        "v": "0x25",
        "status": 1,
        "logs": ['0x636f6e6669726d6564'],
    },{
        "from": "0xa331e3af29f2855dcc3ad74d4ad54c773778b3ac",
        "hash": "0xa0f7ad19eefe473f4830ceb0ae9b4d5b779710ef414a7191aad977c209d4faa7",
        "data": "0xa9059cbb000000000000000000000000fa4b5be3f2f84f56703c42eb22142744e95a2c5800000000000000000000000000000000000000000000003c1096c1907cd00000",
        "nonce": "0x5c8e4dfa",
        "r": "0x8dbebde4ef2c9f5f9b6ad8e0e09acd6e7b8357b50cacfea806ce42daeef33a09",
        "s": "0x61d47a98065d3170500a61e26f30fcf14a4bc99bba9545ace2b229def347b941",
        "to": "dib.contract",
        "v": "0x25",
        "status": 1,
        "logs": ['0x636f6e6669726d6564'],
    }]
}
```

---


## Error Code

Code | info
---|---
4001 | AccessKey error
4012 | 可用装备数量不足
4013 | 订单不存在
4014 | nonce repeated
4015 | 目标地址不存在
4016 | 账户不存在或未绑定steam
4017 | 交易创建失败
4018 | 装备编号错误
4020 | 加密签名错误
4021 | 数量超出单次限额
5000 | Server error