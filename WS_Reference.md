# Reference

## Candlestick Data

**ticker.$symbol**

| key         | necessary  | type     | description   | value |
| --- | ---  | --- | --- | --- |
| symbol | true  | string | Pairs | biex2eth, bnb2eth, jop2eth.... |


## Request Ticker

 ticker.$symbol$ 
 
```
//request
{
  "channel": "ticker.biex2eth"
}
```

Response recent Ticker

**example**

```
//request
{
  "channel": "ticker.biex2eth"
}
```

```
//response
{
    "channel":" ticker.biex2eth",
    "data":{
        "ask":2478.5,
        "bid":2478.3,
        "high":2555,
        "low":2466,
        "last":2478.51,
        "change":0.002,
        "timestamp":1411718074965,
        "volume":49020.30
    }
}
```

After subscribe,you will receive updates upon any change.

```
{
    "channel":" ticker.biex2eth",
    "data":{
        "ask":2478.5,
        "bid":2478.3,
        "high":2555,
        "low":2466,
        "last":2478.51,
        "change":0.002,
        "timestamp":1411718074965,
        "volume":49020.30
    }
}
```


## Subscribe Depth 

depth.$symbol

```
{
  "channel": "depth.biex2eth"
}
```
| key | necessary| type | description | value |
| --- | --- | --- | --- | --- |
| symbol | true  | string | Pairs | biex2eth, bnb2eth, jop2eth.... |

**example**

```
//request
{
  "channel": "depth.biex2eth"
}
```

```
//response
{
    "channel":" depth.biex2eth",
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
    "channel":" depth.biex2eth",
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
  "channel": "trade.biex2eth"
}
```

```
//response
{
    "channel":" trades.biex2eth ",
    "data":[
        {"amount":"10.0000","direction":"buy","price":"0.15","timestamp":"1526342400000"},
        {"amount":"10.0000","direction":"buy","price":"0.15","timestamp":"1526342400000"}
    ]
}
```

After subscribe,you will receive updates upon any change.

```
{
    "channel":" trades.biex2eth ",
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
| symbol | true  | string | Pairs | biex2eth, bnb2eth, jop2eth... |
| type | true | string | KLine period | 1m, 5m, 15m, 30m, day, hour |

#### example

```
//request
{
  "channel": "kline.1m.biex2eth"
}
```

```
//response
{
    "channel":"kline.1m.biex2eth",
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
    "channel":"kline.1m.biex2eth",
    "data":[
      {"amount":"995.37","close":"995.37","open":"995.37","high":"995.37","low":"995.37", "volume":"995.37","timestamp":"1490337840000"},
      {"amount":"995.37","close":"995.37","open":"995.37","high":"995.37","low":"995.37","volume":"995.37","timestamp":"1490337840000"},
      {"amount":"995.37","close":"995.37","open":"995.37","high":"995.37","low":"995.37","volume":"995.37","timestamp":"1490337840000"}
     ]
}
```
