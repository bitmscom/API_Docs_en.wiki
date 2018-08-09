# Reference

## Candlestick Data

**ticker.$symbol**

| key         | necessary  | type     | description   | value |
| --- | ---  | --- | --- | --- |
| symbol | true  | string | Pairs | btc2usd .... |


## Request Ticker

 ticker.$symbol$ 
 
```
//request
{
  "channel": "ticker.btc2usd"
}
```

Response recent Ticker

**example**

```
//request
{
  "channel": "ticker.btc2usd"
}
```

```
//response
{
    "channel":" ticker.btc2usd",
    "data":{
        "ask":2478.5,
        "bid":2478.3,
        "high":2555,
        "low":2466,
        "last":2478.51,
        "change":0.002,
        "timestamp":1411718074965,
        "volume":49020.30,
        "idxAvg":"6321.50000000"
    }
}
```

After subscribe,you will receive updates upon any change.

```
{
    "channel":" ticker.btc2usd",
    "data":{
        "ask":2478.5,
        "bid":2478.3,
        "high":2555,
        "low":2466,
        "last":2478.51,
        "change":0.002,
        "timestamp":1411718074965,
        "volume":49020.30,
        "idxAvg":"6321.50000000"
    }
}
```


## Subscribe Depth 

depth.$symbol

```
{
  "channel": "depth.btc2usd"
}
```
| key | necessary| type | description | value |
| --- | --- | --- | --- | --- |
| symbol | true  | string | Pairs | btc2usd .... |

**example**

```
//request
{
  "channel": "depth.btc2usd"
}
```

```
//response
{
    "channel":" depth.btc2usd",
    "data":{
        "asks":[
            ["1.88","2.025"],
            ["2.5","2.4"],
            ["3","12.203"]
        ],
        "bids":[
            ["2","17.234"],
            ["1.01","6"],
            ["0.88","3"]
        ],
    }
}
```

After subscribe,you will receive updates upon any change.

```
{
    "channel":" depth.btc2usd",
    "data":{
        "asks":[
            ["1.88","2.025"],
            ["2.5","2.4"],
            ["3","12.203"]
        ],
        "bids":[
            ["2","17.234"],
            ["1.01","6"],
            ["0.88","3"]
        ],
    }
}
```

`data` description

```
  "data": {
    "bids": [
    		[buy1 price,buy1 volume]
    		[buy2 price,buy2 volume]
    		//more data here
    ]
    "asks": [
    		[sell1 price,sell1 volume]
    		[sell2 price,sell2 volume]
    		//more data here
    ]
  }
```

## Subscribe Trades

 trades.$symbol  

```
//request
{
  "channel": "trade.btc2usd"
}
```

```
//response
{
    "channel":" trades.btc2usd",
    "data":[
        {"amount":"10.0000","direction":"buy","price":"0.15","timestamp":"1526342400000"},
        {"amount":"10.0000","direction":"buy","price":"0.15","timestamp":"1526342400000"}
    ]
}
```

After subscribe,you will receive updates upon any change.

```
{
    "channel":" trades.btc2usd ",
    "data":[
        {"amount":"10.0000","direction":"buy","price":"0.15","timestamp":"1526342400000"},
        {"amount":"10.0000","direction":"buy","price":"0.15","timestamp":"1526342400000"}
    ]
}
```


## Request KLine 

**kline.$type.$symbol**

| key         | necessary  | type     | description   | value |
| --- | ---  | --- | --- | --- |
| symbol | true  | string | Pairs | btc2usd ... |
| type | true | string | KLine period | 1m, 5m, 15m, 30m, day, hour |

#### example

```
//request
{
  "channel": "kline.1m.btc2usd"
}
```

```
//response
{
    "channel":"kline.1m.btc2usd",
    "data":[
      {"amount":"995.37","close":"995.37","open":"995.37","high":"995.37","low":"995.37", "volume":"995.37","timestamp":"1490337840000"},
      {"amount":"995.37","close":"995.37","open":"995.37","high":"995.37","low":"995.37","volume":"995.37","timestamp":"1490337840000"},
      {"amount":"995.37","close":"995.37","open":"995.37","high":"995.37","low":"995.37","volume":"995.37","timestamp":"1490337840000"}
     ]
}
```

After subscribe,you will receive updates upon any change.

```
{
    "channel":"kline.1m.btc2usd",
    "data":[
      {"amount":"995.37","close":"995.37","open":"995.37","high":"995.37","low":"995.37", "volume":"995.37","timestamp":"1490337840000"},
      {"amount":"995.37","close":"995.37","open":"995.37","high":"995.37","low":"995.37","volume":"995.37","timestamp":"1490337840000"},
      {"amount":"995.37","close":"995.37","open":"995.37","high":"995.37","low":"995.37","volume":"995.37","timestamp":"1490337840000"}
     ]
}
```
