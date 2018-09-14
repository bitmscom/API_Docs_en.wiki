# Trade Data API

### Common Request

#### GET /api/v1/common/currencys 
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
#### GET /api/v1/common/symbols
Request: none

Response:
```
{
	"status": "ok",
	"data": [
		{
			"baseCurrency": "USD",
			"quoteCurrency": "BTC",
			"pricePrecision": "8",
			"amountPrecision": "0",
			"symbolPartition": "bitms"
		},
		{
			"baseCurrency": "BTC",
			"quoteCurrency": "EUR",
			"pricePrecision": "2",
			"amountPrecision": "4",
			"symbolPartition": "bitms"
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
#### GET /api/v1/common/timestamp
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
#### GET /api/v1/account/info
Request: none

Response:
```
{
	"status": "ok",
	"data": {
		"accountName": "bitmsTest@bitms.com",
		"lang": "zh_CN",
		"accountStatus": "normal"
	}
}
```
data description 
```
     accountName : account name
     lang : Language
     accountStatus : User status (normal, frozen)
```
### Fund Request
#### GET /api/v1/fund/pureSpotAsset
Request: 

| param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| currency    | false| string | currency  |   |  btc, usd...|

Response:
```
{
	"status": "ok",
	"data": [
		{
			"amount": 0,
			"currency": "BTC",
			"frozenAmount": 0,
			"availableAmount": 0
		}
	]
}
```
data description 
```
     currency : Currency
     amount : Account balance
     frozenAmount : Freeze balance
     availableAmount: Available Balance
```

#### GET /api/v1/fund/leveragedAccountInfo 
Request: 

| param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| symbol    | false  | string | symbol  |   |  btc2usd...|

Response:
```
{
	"status": "ok",
	"data": {
		"accountFundAsset": 0.00000000,
		"accountPositionValue": 0.00000000,
		"btcMarkAvailableAmount": 0,
		"direction": "None",
		"explosionPrice": 0,
		"openPositonAvg": 0,
		"profit": 0,
		"profitAndLoss": 0.0000,
		"profitRate": 0,
		"realTimeLeverage": "0",
		"startLever": 0,
		"startMargin": 0,
		"startPlatPrice": 6393,
		"usdMarkAvailableAmount": 0
	}
}
```
data description 
```
     accountFundAsset : Account assets
     accountPositionValue : Current USD position value
     direction : Account position direction(Long, Short, None)
     explosionPrice : Estimated price
     profitAndLoss : Week profit and loss
     usdMarkAvailableAmount: Usd mark balance
     btcMarkAvailableAmount: Btc mark balance
     openPositonAvg: Opening price
     startPlatPrice: Settlement base price
     startMargin: Starting margin
     startLever: Starting lever
     realTimeLeverage: Real-time leverage
     profit: Income ratio
```

#### POST /api/v1/fund/withdraw
Request: 

| param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| address    | true  | string | Withdrawal address  |   |   |
| currency    | true  | string | Currency  |   |   |
| amount    | true  | string | Withdrawal amount  |   |   |
| fundPwd    | true  | string | Fund Password  |   |   |

> withdraw amount maximum retention of four decimal places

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
#### POST /api/v1/fund/withdraw_cancel
Request: 

| param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| withdrawId    | true  | string | Withdrawal ID  |   |   |

Response:
```
{
	"status" : "ok",
	"data": "24356797644"
}
```
data description 
```
    data : Withdrawal ID
```
#### GET /api/v1/fund/withdraw_records 
Request: 

| param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| currency    | true  | string | Currency  |   |  btc, usd...|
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

#### GET /api/v1/fund/deposit_records 
Request: 

| param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| currency    | true  | string | currency  |   | btc, usd...|
| page    | false  | Integer | Current page number  | 1  |  |
| rows    | false  | Integer | number of lines per page  | 10  |  |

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
    fee : order fee
    state : Recharge state
    txHash : Transaction hash
```
### Trade Request
#### POST /api/v1/order/orders
Request: 

| param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| symbol    | true  | string | symbol  |   |  btc2usd...|
| type    | true  | string | Transaction Type: market, limit  |   |  |
| direct    | true  | string | Transaction direction: buy, sell  |   |  |
| amount    | true  | string | Number of orders (cont)  |   |  |
| price    | true  | string | order price  |   |  |

> Currently only the limit type is supported.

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

#### POST /api/v1/order/order_cancel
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
#### POST /api/v1/order/order_cancel_batch
Request: 

| param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| orderIds    | true  | List | Order ID set, no more than 50 order ids in a single order  |   |  |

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
#### GET /api/v1/order/order_info
Request: 

| param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| orderId    | true  | Long | Order ID |   |  |

Response:
```
{
	"status": "ok",
	"data": {
		"accountId": "115692871901777920",
		"orderId": "123239394764132352",
		"price": "9100",
		"source": "api",
		"state": "noDeal",
		"symbol": "btc2usd",
		"type": "limit",
		"direct": "buy",
		"amount": "0.1",
		"dealAmount": "0.01",
		"dealFee": "0.01",
		"finishedTime": "1534210920767",
		"cancelTime": "1534210920800",
		"createTime": "1534210948375"
	}
}
```
data description 

```
        accountId: Account ID
        orderId: Order ID
        price: Order price
        source: Order source
        state: Order Status：noDeal, partialDeal, allDeal, withDrawed
        symbol: symbol
        type: market, limit 
        direct: buy, sell
        amount: order amount (cont)
        dealAmount: deal amount (cont)
        dealFee: deal fee
        finishedTime: finished time
        cancelTime: cancel time
        createTime: create time
```
#### GET /api/v1/order/deal_info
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
			"dealId": "123590577030721536",
			"orderId": "123590473188118528",
			"symbol": "btc2usd",
			"dealAmount": "0.01",
			"dealPrice": "90",
			"dealTime": "1534210948533",
			"source": "api",
			"type": "buy"
		},
		...
	]
}
```
data description 

```
    dealId: Order transaction record ID
    orderId: Order ID
    symbol: symbol
    dealAmount: deal amount (cont)
    dealPrice: deal price
    dealTime: Transaction time
    source:Order source
    type: market, limit
```
#### GET /api/v1/order/order_current
Request: 

| param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| symbol    | true  | string | symbol  |   | btc2usd...|
| page    | false  | Integer | Current page number  |    |   |
| rows    | false  | Integer | Number of pages per page  |   |   |
| direct    | false  | string | Transaction direction: buy, sell  |   | |
| type    | false  | string | Transaction Type: market, limit  |   |  |

Request data description
```
page and rows are not passed, then all data is queried.
```

Response:
```
{
	"status": "ok",
	"data": {
		"list": [
			{
				"amount": 0.01,
				"createTime": 1533696309128,
				"direct": "sell",
				"dealAmount": 0,
				"dealFee": 0,
				"id": 121431966917595136,
				"price": 19000,
				"source": "api",
				"state": "noDeal,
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
	amount: Number of orders (cont)
	createTime: Order creation time
	direct: buy, sell
	dealAmount: Number of transactions (cont)
	dealFee: Transaction fee
	id: Order ID
	price: Order price
	source: Order source
	state: noDeal, partialDeal, allDeal, withDrawed
	symbol: symbol
	type: market, limit
```
#### GET /api/v1/order/order_history
Request: 

| param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| symbol    | true  | string | symbol  |   | btc2usd...|
| page    | false  | Integer | Current page number  | 1   |   |
| rows    | false  | Integer | Number of pages per page  | 10  |   |
| type    | true  | string | Transaction Type: market, limit  |   |  |
| direct    | true  | string | Transaction direction: buy, sell  |   |  |
| state    | false  | string | Order status combination, Use ',' to split. (noDeal, partialDeal, allDeal, withDrawed)  |   |   |

Response:
```
{
	"status": "ok",
	"data": {
		"list": [
			{
				"amount": 100,
				"createTime": 1533634492074,
				"direct": "buy",
				"dealAmount": 0,
				"dealFee": 0,
				"id": 121172662394294272,
				"price": 10000,
				"source": "web",
				"state": "withDrawed",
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
	amount: Number of orders (cont)
	createTime: Order creation time
	direct: buy, sell
	dealAmount: Number of transactions (cont)
	dealFee: Transaction fee
	id: Order ID
	price: Order price
	source: Order source
	state: noDeal, partialDeal, allDeal, withDrawed
	symbol: symbol
	type: market, limit
```