# General

### SSL Websocket Connection

> bitms: wss://api.bitms.com/ws/v1

### Channel

Requesting and subscribing to the data need to use the `channel`

| type      | topic                     | description                                       |
| ------------- | ---------------------------- | ---------------------------------------- |
| Ticker | ticker.$symbol        |                                          |
| Depth  | depth.$symbol   | |
| Trades  | trades.$symbol  |                                          |
| KLine         | kline.$type.$symbol | $type ：{ 1m, 5m, 15m, 30m, day, hour } |

`$symbol` ： { btc2usd ... }

### Subscribe

To receive data you have to send a "channel" message first.

```
`"channel"` use the **channel**,as above "Channel".
```

**correct sample**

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
        "idxAvg":"6321.50000000",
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
//example
{
    "channel":" ticker.btc2usd",
    "data":{
        "ask":2478.5,
        "bid":2478.3,
        "high":2555,
        "idxAvg":"6321.50000000",
        "low":2466,
        "last":2478.51,
        "change":0.002,
        "timestamp":1411718074965,
        "volume":49020.30
     }
}
```

**error example**

wrong symbol


```
//response
{
}
```
