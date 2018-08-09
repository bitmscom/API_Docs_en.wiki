# Trade Data API

### Common Request

#### GET /common/currencys 
Request: none

Response:
```
{
	"status": "ok",
	"data": [
		[
			"usd",
			"USDollar"
		],
		[
			"btc",
			"Bitcoin"
		]
	]
}
```
data description 
```
     currency list
```
#### GET /common/symbols
Request: none

Response:
```
{
	"status": "ok",
	"data": [
		{
			"baseCurrency": "BIEX",
			"quoteCurrency": "BTC",
			"pricePrecision": "8",
			"amountPrecision": "0",
			"symbolPartition": "biex"
		},
		{
			"baseCurrency": "BTC",
			"quoteCurrency": "EUR",
			"pricePrecision": "2",
			"amountPrecision": "4",
			"symbolPartition": "biex"
		}
	]
}
```
data description 
```
     baseCurrency : Base currency
     quoteCurrency : Valuation currency
     pricePrecision : Price precision digits
     amountPrecision : Number of digits of precision
     symbolPartition : Trading area
```
#### GET /common/timestamp
Request: none

Response:
```
{
	"status": "ok",
	"data": 1533195913499
}
```
data description 
```
     data : timestamp
```
### Account Request
#### GET /account/info
Request: none

Response:
```
{
	"status": "ok",
	"data": {
		"id": 111998892555374592,
		"accountName": "yukai0625@qq.com",
		"lang": "zh_CN",
		"accountStatus": "working"
	}
}
```
data description 
```
     id : User ID
     accountName : account name
     lang : Language
     accountStatus : User status (working, frozen, logout)
```
### Fund Request
#### GET /fund/pureSpotAsset
Request: 

| param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| currency    | false| string | currency  |   | biex, btc, eth...|

Response:
```
{
	"status": "ok",
	"data": [
		{
			"amount": 0,
			"currency": "BTC",
			"frozenAmount": 0,
			"usableAmount": 0
		}
	]
}
```
data description 
```
     amount : Account balance
     currency : Currency
     frozenAmount : Freeze balance
     usableAmount : Available Balance
```
#### GET /fund/leveragedSpotAsset 
Request: 

| param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| symbol    | false  | string | symbol  |   | biex2eth, btc2usd, jop2eth...|

Response:
```
{
	"status": "ok",
	"data": [
		{
			"amount": 8356,
			"currency": "USD",
			"frozenAmount": 0,
			"loanAmount": 0,
			"usableAmount": 8356
		},
		{
			"amount": 998,
			"currency": "BTC",
			"frozenAmount": 0,
			"loanAmount": 0,
			"usableAmount": 998
		}
	]
}
```
data description 
```
     amount : Account balance
     currency : Currency
     frozenAmount : Freeze balance
     loanAmount : Borrowing amount
     usableAmount : Available Balance
```
#### POST /fund/withdraw
Request: 

| param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| address    | true  | string | Withdrawal address  |   |   |
| currency    | true  | string | Currency  |   |   |
| amount    | true  | string | Withdrawal amount  |   |   |
| trade_pwd    | true  | string | Fund Password  |   |   |

Response:
```
{
	"status": "ok",
	"data": "24356797644"
}
```
data description 
```
     data : Withdrawal ID 
```
#### POST /fund/withdraw_cancel
Request: 

| param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| withdrawId    | true  | string | Withdrawal ID  |   |   |

Response:
```
{
	"status" : "ok",
	"data": ""
}
```
data description 
```
    data : Withdrawal ID
```
#### GET /fund/withdraw_records 
Request: 

| param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| currency    | true  | string | Currency  |   | biex, btc, eth...|
| page    | false  | Integer | Current page number  | 1  | |
| rows    | false  | Integer | Number of pages per page  | 10  | |

Response:
```
{
	"status": "ok",
	"data": {
		"list": [
			{
				"address": "1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa",
				"amount": 0.0015,
				"createTime": "1533533364393",
				"fee": 0,
				"state": "cancel",
				"txHash":"b7651c91ebfdaaf985c3b72e8f488e352822c4c62ffff6274311dc7a3b523b40"
			}, 
			...
		],
		"page": {
			"endIndex": 10,
			"hasNextPage": false,
			"hasPreviousPage": false,
			"page": 1,
			"rows": 10,
			"startIndex": 0,
			"totalPage": 1,
			"totalRows": 10
		}
	}
}
```
Pagination data description
```
    endIndex : Record end position
    startIndex : Record start position
    hasNextPage : Is there a next page?
    hasPreviousPage : Is there a previous page?
    page : Current page number
    rows : Paging Size
    totalPage : Total pages
    totalRows : Total amount
```
data description 
```
    address : Withdrawal address 
    amount : Withdrawal amount
    createTime : Order Created Time (ms)
    fee : The fee for the order.
    state : Withdraw state, as follows
    txHash : Transaction hash
```
withdraw status:

| value  | description  |
| ------------ |  ----------- |
| noApprove    			| 	No review required  	|
| auditPending    		| 	Pending review  		|
| auditReject    		| 	Audit rejection  	|
| checkPending    		| 	Pending review  		|
| checkReject    		| 	Review rejection  	|
| noTransfer    		| 	No need to transfer  	|
| unTransfer    		| 	Not dialed  		|
| unconfirm    			| 	unconfirmed  		|
| confirm    			| 	confirmed  		|

#### GET /fund/deposit_records 
Request: 

| param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| currency    | true  | string | currency  |   | biex, btc, eth...|
| page    | false  | Integer | Current page number  | 1  |  |
| rows    | false  | Integer | Number of pages per page  | 10  |  |

Response:
```
{
	"status": "ok",
	"data": {
		"list": [
			{
				"address": "1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa",
				"amount": 0.0015,
				"createTime": "1533533364393",
				"fee": 0,
				"state": "cancel",
				"txHash":"b7651c91ebfdaaf985c3b72e8f488e352822c4c62ffff6274311dc7a3b523b40"
			}, 
			...
		],
		"page": {
			"endIndex": 10,
			"hasNextPage": false,
			"hasPreviousPage": false,
			"page": 1,
			"rows": 10,
			"startIndex": 0,
			"totalPage": 1,
			"totalRows": 10
		}
	}
}
```
data description 
```
    address : Withdrawal address
    amount : Withdrawal amount
    createTime : Order Created Time (ms)
    fee : The fee for the order.
    state : Recharge state
    txHash : Transaction hash
```
### Trade Request
#### POST /order/orders
Request: 

| param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| symbol    | true  | string | symbol  |   | biex2eth, btc2usd...|
| type    | true  | string | Transaction Type: market, limit  |   |  |
| direct    | true  | string | Transaction direction: buy, sell  |   |  |
| amount    | true  | string | Number of orders  |   |  |
| price    | true  | string | Entrusted price (required when type is limit)  |   |  |

Response:
```
{
	"status": "ok",
	"data": "32456743343"
}
```
data description 
```
    data : Order ID
```
#### POST /order/order_batch 
Request: 

| param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| symbol    | true  | string | Transaction pair combination, using ',' split  |   | biex2eth, btc2usd...|
| type    | true  | string | Transaction Type: market, limit  |   |  |
| direct    | true  | string | Transaction direction: buy, sell  |   |  |
| amount    | true  | string | Number of orders  |   |  |
| price    | true  | string | Entrusted price (required when type is limit)  |   |  |

Response:
```
{
	"status": "ok",
	"data": [
		{
			"result": "success",
			"orderId": 212323432
		},
		{
			"result": "failed",
			"errorMsg": "Ask price [1000, 9000]"
		},
		...
	]
}
```
data description 
```
    orderId : Order ID
    result : Order Status
    errorMsg : Error message returned when the order fails
```
#### POST /order/order_cancel
Request: 

| param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| orderId    | true  | Long | Order ID  |   |  |

Response:
```
{
	"status": "ok",
	"data": "13234212"
}
```
data description 
```
    data : Order ID
```
#### POST /order/order_cancel_batch
Request: 

| param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| orderId    | true  | List | Order ID set, no more than 50 order ids in a single order  |   |  |

Response:
```
{
	"status": "ok",
	"data": [
		{
			"result": "success",
			"orderId": 212323432
		},
		{
			"orderId":"",
			"result": "failed",
			"errorMsg": "This order status can not cancel"
		}, 
		...
	]
}
```
data description 
```
    orderId : Order ID
    result : Order Status
    errorMsg : Error message returned when order cancellation fails
```
#### GET /order/order_info
Request: 

| param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| orderId    | true  | Long | Order ID |   |  |

Response:
```
{
	"status": "ok",
	"data": {
		"symbol": "biex2eth",
		"amount": "1",
		"canceledAt": "58712982",
		"createdAt": "12323423",
		"fieldAmount": "0.1",
		"fieldCashAmount": "1900",
		"fieldFees": "0.1",
		"finishedAt": "3223313",
		"id": "12323423443",
		"price": "46000",
		"source": "api",
		"state": "filled",
		"type": "limit",
		"direct": "buy"
	}
}
```
data description 

```
    symbol: symbol
    amount: Order amount
    canceledAt: Order cancellation time
    createdAt: Order creation time
    fieldAmount: Number of transactions
    fieldCashAmount: Total amount of transactions
    fieldFees: Transaction fee 
    finishedAt: Last transaction time
    id: Order ID
    price: Order price
    source: Order source
    state: Order Status：pre-submitted, submitted, partial-filled, filled, canceled
    type: market, limit
    direct: buy, sell
```
#### GET /order/deal_info
Request: 

| param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| orderId    | true  | Long | Order ID |   |  |

Response:
```
{
	"status": "ok",
	"data": [
		{
			"symbol": "biex2eth",
			"createDate": "2786167789986",
			"filledAmount": "0.1",
			"filledFees": "0.001",
			"id": "119618865763192832",
			"matchId": "113551292940423168",
			"orderId": "113496842200682496",
			"price": "7800",
			"source": "api",
			"type": "limit"
		},
		...
	]
}
```
data description 

```
    symbol : symbol
    createDate : Transaction time
    filledAmount : Volume
    filledFees : Transaction fee
    id : Order transaction record ID
    matchId : Match ID
    orderId : Order ID
    price : deal price
    source : Order source
    type : market, limit
```
#### GET /order/order_current
Request: 

| param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| symbol    | true  | string | symbol  |   | biex2eth, btc2usd, cat2eth...|
| page    | false  | Integer | Current page number  | 1   |   |
| rows    | false  | Integer | Number of pages per page  | 10  |   |
| startData  | false  | Long | Query start date (timestamp format)  |   |   |
| endData    | false  | Long | Query end date (timestamp format)  |   |   |

Response:
```
{
	"status": "ok",
	"data": {
		"list": [
			{
				"amount": 0.01,
				"createAt": 1533696309128,
				"direct": "sell",
				"fieldAmount": 0,
				"fieldCashAmount": 0,
				"fieldFees": 0,
				"id": 121431966917595136,
				"price": 19000,
				"source": "api",
				"state": "pre-submitted",
				"symbol": "btc2usd",
				"type": "limit"
			},
			...
		],
		"page": {
			"endIndex": 10,
			"hasNextPage": false,
			"hasPreviousPage": false,
			"page": 1,
			"rows": 10,
			"startIndex": 0,
			"totalPage": 1,
			"totalRows": 4
		}
	}
}
```
data description 
```
	amount: Number of orders
	createAt: Order creation time
	direct: buy, sell
	fieldAmount: Number of transactions
	fieldCashAmount: Total amount of transactions
	fieldFees: Transaction fee
	id: Order ID
	price: Order price
	source: Order source
	state: pre-submitted, submitting, submitted, partial-filled, filled, canceled
	symbol: symbol
	type: market, limit
```
#### GET /order/order_history
Request: 

| param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| symbol    | true  | string | symbol  |   | biex2eth, btc2usd, cat2eth...|
| page    | false  | Integer | Current page number  | 1   |   |
| rows    | false  | Integer | Number of pages per page  | 10  |   |
| type    | true  | string | Transaction Type: market, limit  |   |  |
| direct    | true  | string | Transaction direction: buy, sell  |   |  |
| states    | false  | string | Order status combination, Use ',' to split. (pre-submitted, submitted, partial-filled, filled, canceled)  |   |   |
| startData  | false  | Long | Query start date (timestamp format)  |   |   |
| endData    | false  | Long | Query end date (timestamp format)  |   |   |

Response:
```
{
	"status": "ok",
	"data": {
		"list": [
			{
				"amount": 100,
				"createAt": 1533634492074,
				"direct": "buy",
				"fieldAmount": 0,
				"fieldCashAmount": 0,
				"fieldFees": 0,
				"id": 121172662394294272,
				"price": 10000,
				"source": "web",
				"state": "canceled",
				"symbol": "btc2usd",
				"type": "limit"
			},
			...
		],
		"page": {
			"endIndex": 10,
			"hasNextPage": false,
			"hasPreviousPage": false,
			"page": 1,
			"rows": 10,
			"startIndex": 0,
			"totalPage": 1,
			"totalRows": 5
		}
	}
}
```
data description 
```
	amount: Number of orders
	createAt: Order creation time
	direct: buy, sell
	fieldAmount: Number of transactions
	fieldCashAmount: Total amount of transactions
	fieldFees: Transaction fee
	id: Order ID
	price: Order price
	source: Order source
	state: pre-submitted, submitting, submitted, partial-filled, filled, canceled
	symbol: symbol
	type: market, limit
```