# API Reference

#### GET /api/v1/allTicker   Get allTicker

Request : none 

Response: 
```
{
  "btc2usd" : {
     "ask":"33.16",			//Sell price
     "bid":"33.15",			//Buy price
     "change":"0.001"		        //Rise and fall
     "high":"34.15",			//The highest price
     "idxAvg":"6353.00000000"           //Average price of index
     "last":"33.15",			//Latest transaction price
     "low":"32.05",			//Minimum price
     "name":"BIEX",                     //currency name
     "timestamp":1526578798 		//time stamp
     "volume":"10532696.39199642"	//The latest 24 hour volume
  },
  "bnb2eth" : {
     "ask":"23.36",			
     "bid":"22.25",			
     "change":"0.008"		        
     "high":"32.35",
     "idxAvg":"6253.00000000",			
     "last":"30.05",			
     "low":"29.68",	
     "name":"BNB",		
     "timestamp":1526577528 		
     "volume":"10532579.39193642"
  }
  // more data here
}
```
 data description 
```
     ask:Sell price
     bid:Buy price
     change:Rise and fall
     high:The highest price
     idxAvg:Average price of index
     last:Latest transaction price
     low:Minimum price
     name:currency name
     timestamp:time stamp
     volume:The latest 24 hour volume
```
Example: 

```
Request:
	/* GET /api/v1/allTicker */
Response:
	{
           "btc2usd" : {
                "ask":"33.16",			   //Sell price
                "bid":"33.15",			   //Buy price
                "change":"0.001"		   //Rise and fall
                "high":"34.15",			   //The highest price
                "idxAvg":"6353.00000000",          //Average price of index
                "last":"33.15",			   //Latest transaction price
                "low":"32.05",			   //Minimum price
                "name":"BIEX",                     //currency name
                "timestamp":1526578798 		   //time stamp
                "volume":"10532696.39199642"	   //The latest 24 hour volume
             },
             "bnb2eth" : {
                "ask":"23.36",			
                "bid":"22.25",			
                "change":"0.008"		        
                "high":"32.35",	
                "idxAvg":"6253.00000000",		
                "last":"30.05",			
                "low":"29.68",	
                "name":"BNB",		
                "timestamp":1526577528, 		
                "volume":"10532579.39193642"	
              }
              // more data here
        }
```


#### GET /api/v1/ticker Get Ticker

Request: 

| Param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| symbol    | true  | string | Pairs  |   | btc2usd, bnb2eth, jop2eth...|

Response: 

```
  {
     "ask":"33.16",			//Sell price
     "bid":"33.15",			//Buy price
     "change":"0.001"		        //Rise and fall
     "high":"34.15",			//The highest price
     "idxAvg":"6353.00000000",          //Average price of index
     "last":"33.15",			//Latest transaction price
     "low":"32.05",			//Minimum price
     "timestamp":1526578798 		//time stamp
     "volume":"10532696.39199642"	//The latest 24 hour volume
  }

```
data description 
```
     ask:Sell price
     bid:Buy price
     change:Rise and fall
     high:The highest price
     idxAvg:Average price of index
     last:Latest transaction price
     low:Minimum price
     timestamp:time stamp
     volume:The latest 24 hour volume
```

Example: 

```
Request:
	/* GET /api/v1/ticker?symbol=btc2usd*/
Response:
	{
	     "ask":"33.16",
	     "bid":"33.15",
	     "change":"0.001"
	     "high":"34.15",
             "idxAvg":"6353.00000000",
	     "last":"33.15",
	     "low":"32.05",
	     "timestamp":1526578798 
	     "volume":"10532696.39199642"
	}
```

Erroneous Example:

```
/* GET /api/v1/ticker?symbol=not-exist */
{
}
```


#### GET /api/v1/depth   Get Depth  

Request:

| Param   | required  | data type      | description    | default   | value range   |
| ------  | ----- | ------ | ------  | ----- | -------  |
| symbol     | true  | string | trading asset    |       | btc2usd, bnb2eth, jop2eth... |


Response :

```
  {
    "bids":  [price , amount ] 
    "asks":  [price , amount ] 
  }
```

Example:

```
/* GET /api/v1/depth?symbol=btc2usd*/
{
     "asks": [
	 [792, 5],
	 [789.68, 0.018],
	 [788.99, 0.042]
     ],
     "bids": [
	[787.1, 0.35],
	[787, 12.071],
	[786.5, 0.014],
	[786.2, 0.38]
     ]
}
```

Erroneous Example:
```
/* GET /api/v1/depth?symbol=btc2usd&type=not-exist */
{
     "asks": [
     ],
     "bids": [
     ]
}
```

#### GET /api/v1/trades  Trades Detail 

Request:

| Param   | required  | data type      | description    | default   | value range   |
| ------  | ----- | ------ | ------  | ----- | -------  |
| symbol     | true  | string | trading asset    |       | btc2usd, bnb2eth, jop2eth... |

Response: 

```
[
    {
        "amount": "733.0000",
        "direction": "buy",
        "price": "0.00000202",
        "timestamp": 1527054357569
     }
]
```
data description 
```
amount:Number of transactions
direction: Business type
price:Transaction price
timestamp: time stamp
```

Example:

```
/* GET /api/v1/trades?symbol=btc2usd */
[
   {
       "price": "1420713686",
       "amount": "1367130137000",
       "direction": 1773.1,
       "timestamp": 0.656
    }
]
```

Erroneous Example:
```
/* GET /api/v1/trades?symbol=not-exist */
{
}
```

#### GET /api/v1/kline  

Request: 

| Param | required  | data type      | description  | default   | value range  |
| ------------ | ----- | ------ | ----- | ----- | ------- |
| symbol       | true  | string | trading asset  |  | btc2usd, bnb2eth, jop2eth...   |
| type       | true  | string |    |    | 1m, 5m, 15m, 30m, day, hour |

Response: 

```
{
   "amount":"609.0000",		
   "close":"0.00000201",	
   "open":"0.00000201",		
   "high":"0.00000203",		
   "low":"0.00000201",		
   "volume":"0.0012"		
   "timestamp":"1527060660000",	
}
```
data description 
```
amount : Volume of transaction
close : collect
open : open
high : high
low : low
volume : Turnover
timestamp : time stamp
```

Example: 

```
/* GET /api/v1/kline?type=1m&symbol=btc2usd */
[
    {
      "amount":"609.0000",		
      "close":"0.00000201",	
      "open":"0.00000201",		
      "high":"0.00000203",		
      "low":"0.00000201",		
      "volume":"0.0012"		
      "timestamp":"1527060660000",	
   }
   // more data here
]
```

Erroneous Example:
```
/* GET /api/v1/kline?type=not-exist&symbol=btc2usd */
{
}

/* GET /api/v1/kline?type=1m&symbol=not-exist */
{
}
```