
## API List
| Content Type | Request Method | Request Type    | Description  | Signature Required |
| ------------ | ----- | ------ | ----- | ----- |
| Symbols&Currency        | [GET /symbols](#get-symbols-get-all-the-trading-symbols-in-bytetradecom)  | GET | Reference information of trading instrument, including base currency, quote precision, etc.  |N |
| Symbols&Currency        | [GET /currencies](#get-currencies-get-currencys-supported-in-bytetradecom)  | GET | The list of currencies available  |N |
| Market Data       | [GET /tickers](#get-tickers)  | GET | Trade summary of a trading day for all symbols or symbol | N |
| Market Data       | [GET /depth](#get-depth-get-market-depth)  | GET | Market Depth of a symbol  | N |
| Market Data       | [GET /klines](#get-klines-get-candlestick-data)   | GET | Kline of a symbol   | N |
| Market Data       | [GET /trades](#get-trades-get-trade-records)  | GET | Trade records of a symbol| N |
|Account	|[GET /balance/](#get-balance-get-balance-in-bytetradecom)|	GET| Get the balance of an account| Y|
|User Order Info	|[GET /orders/open/](#get-ordersopen-get-open-orders-for-an-account)|GET|Get the open orders of an account|N|
|User Order Info	|[GET /orders/closed/](#get-ordersclosed-get-closed-orders-for-an-account)	|GET|Get the closed orders of an account|N|
|User Order Info	|[GET /orders/{id}](#get-ordersid-get-order-info)	|GET|Get the details of an order of an account	|N|
|User Order Info	|[GET /orders/trades](#get-orderstrades-get-detail-match-results)	|GET|Get detail match results	|N|
|Withdraw/Deposit/Transfer Info	|[GET /depositaddress](#get-depositaddress-get-deposit-address)	|GET|Get deposit address |N|
|Withdraw/Deposit/Transfer Info	|[GET /withdrawals](#get-withdrawals-get-withdrawals-info)	|GET|Get withdrawals info|	N|
|Withdraw/Deposit/Transfer Info	|[GET /deposits](#get-deposits-get-deposit-info)|GET| 	Get deposit info|N|
|Withdraw/Deposit/Transfer Info |[GET /transfers](#get-transfers-get-transfer-info)	|GET|Get transfer info|N|
|Trade	|[POST /transaction](#post-transaction-place-an-order	)|POST|	Place an order	|Y|
|Trade	|[POST /transaction](#post-transaction-Cancel-an-order)|POST|	Cancel an order	|Y|
|Withdraw/Transfer	|[POST /transaction](#post-transaction-create-a-withdraw-application)	|POST|Create a whitdraw application	|Y|
|Withdraw/Transfer	|[POST /transaction](#post-transaction-create-a-withdraw-application)	|POST|Create a transfer application|Y|

####  endpoint
* mainchain https://api-v2.bytetrade.com
* testchain https://api-v2-test.bytetrade.com

####  GET /symbols Get all the trading symbols in bytetrade.com

 Request:
None

Response:
```
symbol list
```

* [bytetrade market structure](https://api-v2.bytetrade.com/symbols)
* [testnet bytetrade market structure](https://api-v2-test.bytetrade.com/symbols)

 Example:
 

```JavaScript
[
    {
      "symbol": "68719476706",     // market symbol, unique
      "name": "ETH/BTC",     // market symbol name, non-unique
      "base": "2",             // base coin currency
      "quote": "32",           // quote coin currency
      "baseName": "ETH",     // base coin code
      "quoteName": "BTC",    // quote coin code
      "active": true,
      "maker": "0.0008",     // maker fee
      "taker": "0.0008",     // taker fee
      "precision": {         // number of decimal digits "after the dot"
        "amount": 8,        
        "price": 10          
      },
      "limits": {
        "amount": {
          "min": "0.00000001", 
          "max": "-1"        // -1 mean inf, no limit
        },
        "price": {
          "min": "0.0000000001", 
          "max": "-1"            // -1 mean inf, no limit
        }
      }
    }
]
```




####  GET /currencies Get currencys supported in bytetrade.com

 Request:

None

#### 其它说明
1. 订单创建.订单创建.账户间转账.每次收取0.0003个BTT作为手续费用;
2. 订单被撮合后.交易手续费费率如上述接口所述.为0.08%.
 

 Response:

```
currency list
```

* [bytetrade currency structure](https://api-v2.bytetrade.com/currencies)
* [testnet bytetrade currency structure](https://api-v2-test.bytetrade.com/currencies)

Example:


```JavaScript
[
      {
        "code": "32",         // currency id, unique
        "name": "BTC",      // currency name, non-unique
        "type": "crypto",
        "fullname": "Bitcoin",
        "active": true,
        "basePrecision": 18,      // in ByteTrade chain, 1 BTC is expressed as 1000000000000000000 integer
        "transferPrecision": 10,  // when transfer in in ByteTrade chain,  the minimum is 0.0000000001
        "externalPrecision": 8,   // in BTC chain, the minimum is 0.00000001
        "chainType":"bitcoin",   
        "chainContractAddress": "",
        "limits": {
            "deposit": {
              "min": "0.001",    
              "max": "-1"        // -1 mean inf, no limit
             },
            "withdraw": {
              "min": "0.01",     
              "max": "-1"        // -1 mean inf, no limit
            }
        }
      }
]
```





#### GET /tickers
Request:

| Param   | required  | data type     | description    | default   | value range   |
| ------  | ----- | ------ | ------  | ----- | -------  |
| symbol     | false  | string | symbol    |       | 68719476706, 4294967297, ... |

Response:

```
ticker list
```

* [bytetrade ticker structure](https://api-v2.bytetrade.com/tickers)
* [testnet bytetrade ticker structure](https://api-v2-test.bytetrade.com/tickers)

Example:
```JavaScript
[
      {
        "symbol": "68719476706",                 // unique id, unique
        "name": "ETH/BTC",                       // string symbol of the market, non-unique
        "base": "2",                             // base coin id
        "quote": "32",                           // quote coin id
        "timestamp": 1559124034283,              // int (64-bit Unix Timestamp in milliseconds since Epoch 1 Jan 1970)
        "datetime": "2019-05-29T10:00:34.283Z",  // ISO8601 datetime string with milliseconds
        "high": "0.031526",                        // highest price
        "low": "0.030771",                         // lowest price
        "open": "0.031009",                        // opening price
        "close": "0.031035",                       // price of last trade (closing price for current period)
        "last": "0.031035",                        // same as `close`, duplicated for convenience
        "change": "2.6e-05",                       // absolute change, `last - open`
        "percentage": "0.084",                     // relative change, `(change/open) * 100`
        "baseVolume": "209771.771",                // volume of base currency traded for last 24 hours
        "quoteVolume": "6519.97393184"             // volume of quote currency traded for last 24 hours
      }
]
```



#### GET /depth Get Market Depth
Request:

| Param   | required  | data type     | description    | default   | value range   |
| ------  | ----- | ------ | ------  | ----- | -------  |
| symbol     | true  | string | symbol    |       | 68719476706, 4294967297, ... |
| limit      | false  | int | asks and bids size    |        |[1,100]|
| type       | false  | string |Depth data type,step0 mean No market depth aggregation, step1\2\3\4\5 mean aggregation precision is symbol-price-precision*10\100\1000\10000\100000|   step0    | step0,step1,step2,step3,step4,step5 |

Response:
```
depth dict
```
* [bytetrade orderbook structure](https://api-v2.bytetrade.com/depth?symbol=68719476706)
* [testnet bytetrade orderbook structure](https://api-v2-test.bytetrade.com/depth?symbol=47244640236)

Example:
```JavaScript
{
      "bids": [
        [
          "0.031138",   // price
          "0.05"        // amount
        ],
        [
          "0.031137",
          "1.94"
        ],
        [
          "0.031136",
          "0.236"
        ]
       ],
      "asks": [
        [
          "0.031147",
          "14.237"
        ],
        [
          "0.031149",
          "0.033"
        ],
        [
          "0.03115",
          "0.417"
        ],
        [
          "0.031151",
          "0.755"
        ],
    "timestamp": 1559549045008,
    "datetime": "2019-06-03T08:04:05.008Z"
}
```



#### GET /klines Get Candlestick Data
Request:

| Param   | required  | data type     | description    | default   | value range   |
| ------  | ----- | ------ | ------  | ----- | -------  |
| symbol     | true  | string | symbol    |       | 68719476706, 4294967297, ... |
| timeframe  | true  | string | kline data type    |        | 1m, 5m,15m,30m,1h,4h,1d,5d,1w,1M |
| since      | false  | int | timestamp in ms to get klines, If since is not sent, the most recent klines will be returned.|      ||
| limit      | false  | int | kline data size    |  100      |[1,500]|

Response:
```
kline list
```
* [bytetrade kline structure](https://api-v2.bytetrade.com/klines?symbol=68719476706&timeframe=1h&limit=500)
* [testnet bytetrade kline structure](https://api-v2-test.bytetrade.com/klines?symbol=47244640236&timeframe=1h&limit=500)

Example:

```JavaScript
[
    [
      1559574540000,      // UTC timestamp in milliseconds, integer
      "0.030753",         // (O)pen price, String
      "0.030778",         // (H)ighest price
      "0.030752",         // (L)owest price
      "0.030778",         // (C)losing price
      "30.716"            // (V)olume (in terms of the base currency)
    ],
    [
      1559574600000,
      "0.030778",
      "0.030789",
      "0.030775",
      "0.030775",
      "86.1294"
    ]
]
```




#### GET /trades Get Trade records
Request:

| Param   | required  | data type     | description    | default   | value range   |
| ------  | ----- | ------ | ------  | ----- | -------  |
| symbol     | true  | string | symbol    |       | 68719476706, 4294967297, ... |
| since      | false  | int | timestamp in ms to get trades, If since is not sent, the most recent trades will be returned.|        ||
| limit      | false  | int | trades data size    |  100      |[1,500]|

Response:
```
trade list
```

* [bytetrade trades structure](https://api-v2.bytetrade.com/trades?symbol=68719476706&limit=500)
* [testnet bytetrade trades structure](https://api-v2-test.bytetrade.com/trades?symbol=47244640236&limit=500)

Example:
```JavaScript
[
    {
      "id": "6863a873ed87443bfc8bd759451d5c9ec4a2dafc",          // string trade id
      "timestamp": 1559633809458,               // Unix timestamp in milliseconds
      "datetime": "2019-06-04T07:36:49.458Z",   // ISO8601 datetime with milliseconds
      "symbol": "68719476706",                    // symbol
      "name": "ETH/BTC",                        // symbol name
      "side": "buy",                            // direction of the trade, "buy" or "sell"
      "price": "0.031118",                      // price in quote currency
      "amount": "0.2379",                       // amount of base currency
      "cost": "0.0074029722"                    // amount of quote currency
    }
]
```


#### GET /balance Get balance in bytetrade.com
Request:

| Param   | required  | data type     | description    | default   | value range   |
| ------  | ----- | ------ | ------  | ----- | -------  |
| userid     | true  | string | userid    |       | Aquila, ... |


Response:
```
balance list
```

* [bytetrade balance structure](https://api-v2.bytetrade.com/balance?userid=bytetrade_token_swaper)
* [testnet bytetrade balance structure](https://api-v2-test.bytetrade.com/balance?userid=transfer_testnet)

Example:
```JavaScript
[
    {
      "code": "32",                              // string coin id
      "name": "BTC",                           // string coin name
      "free": "0.23",                          // money available for trading
      "used": "0.03",                          // money on hold, locked, frozen or pending
      "total": "0.26"                          // total balance (free + used)
    }
]
```


#### GET /orders/open Get open orders for an account
Request:

| Param   | required  | data type     | description    | default   | value range   |
| ------  | ----- | ------ | ------  | ----- | -------  |
| userid     | true  | string | userid    |       | Aquila, , ... |
| symbol     | false  | string | symbol    |       | 68719476706, 4294967297, ... |
| since      | false  | int | timestamp in ms to get open order, If since is not sent, the most recent open order will be returned.|        ||
| limit      | false  | int | openorder data size    |  100      |[1,100]|


Response:
```
open order list
```

* [bytetrade openorder structure](https://api-v2.bytetrade.com/orders/open?userid=bytetrade_token_swaper)
* [testnet bytetrade openorder structure](https://api-v2-test.bytetrade.com/orders/open?userid=transfer_testnet)

Example:
```JavaScript
[
    {
        "id":                "12345-67890:09876/54321", // string
        "txid":              "42d225b12d97441e709c741e1f99b377ec3a3822"   // tx_id in bytetrade
        "datetime":          "2017-08-17 12:42:48.000", // ISO8601 datetime of "timestamp" with milliseconds
        "timestamp":          1502962946216, // order placing/opening Unix timestamp in milliseconds
        "lastTradeTimestamp": 1502962956216, // Unix timestamp of the most recent trade on this order
        "status":     "open",         // "open"
        "symbol":     "68719476706",  // symbol Id
        "name":       "ETH/BTC",      // symbol name
        "type":       "limit",        // "market", "limit"
        "side":       "buy",          // "buy", "sell"
        "price":       "0.029",       // float price in quote currency
        "average":     "0",
        "amount":      "0.000294",    // ordered amount of base currency
        "filled":      "0",           // filled amount of base currency
        "remaining":   "0.000294",    // remaining amount to fill
        "cost":       "0",            // "filled" * "price" (filling price used where available)
        "fee": {                      // fee info, if available
            "code": "32",             // which currency the fee is (usually quote)
            "name": "BTC",
            "cost": "0",             // the fee amount in that currency
            "rate": "0",             // the fee rate (if available)
        }
]
```



#### GET /orders/closed Get closed orders for an account
Request:

| Param   | required  | data type     | description    | default   | value range   |
| ------  | ----- | ------ | ------  | ----- | -------  |
| userid     | true  | string | userid    |       | Aquila, , ... |
| symbol     | false  | string | symbol    |       | 68719476706, 4294967297, ... |
| since      | false  | int | timestamp in ms to get closed order, If since is not sent, the most recent closed order will be returned.|       ||
| limit      | false  | int | closedorder data size    |  100      |[1,100]|

#### 其它说明
1. 如果一个订单.没有任何成交而被取消.则此接口的查询结果中不会包含这个订单.即此接口仅返回完全成交的订单.以及有部分成交后被取消的订单.


Response:
```
closed order list
```

* [bytetrade closedorder structure](https://api-v2.bytetrade.com/orders/closed?userid=bytetrade_token_swaper)
* [testnet bytetrade closedorder structure](https://api-v2-test.bytetrade.com/orders/closed?userid=transfer_testnet)

Example:
```JavaScript
[
    {
        "id":                "a7922889b77005bae42b48cd15db3849a1e89d4b", // string
        "txid":              "42d225b12d97441e709c741e1f99b377ec3a3822",   // tx_id in bytetrade
        "datetime":          "2017-08-17 12:42:48.000", // ISO8601 datetime of "timestamp" with milliseconds
        "timestamp":          1502962946216, // order placing/opening Unix timestamp in milliseconds
        "lastTradeTimestamp": 1502962956216, // Unix timestamp of the most recent trade on this order
        "status":     "closed",             // "closed"
        "symbol":     "68719476706",          // symbol Id
        "name":       "ETH/BTC",            // symbol name
        "type":       "limit",              // "market", "limit"
        "side":       "buy",                // "buy", "sell"
        "price":       "0.03413801",        // float price in quote currency
        "average":     "0.03413801",        // money/filled
        "amount":      "0.001",             // ordered amount of base currency
        "filled":      "0.001",             // filled amount of base currency
        "remaining":   "0",                 // remaining amount to fill
        "cost":       "0.000034138432",     // "filled" * "price" (filling price used where available)
        "fee": {                            // fee info, if available
            "code": "32",                     // which currency the fee is (usually quote)
            "name": "BTC",
            "cost": "0",                    // the fee amount in that currency
            "rate": "0",                    // the fee rate (if available)
        }
    }
]
```



#### GET /orders/{id} Get Order Info
Request:

| Param   | required  | data type     | description    | default   | value range   |
| ------  | ----- | ------ | ------  | ----- | -------  |
| orderid     | true  | string | orderid    |       | a7922889b77005bae42b48cd15db3849a1e89d4b, , ... |



Response:
```
order info dict
```

* [bytetrade orderinfo structure](https://api-v2.bytetrade.com/orders/2a42c54249f1fd27987848fbb5117b8b4b597235)
* [testnet bytetrade orderinfo structure](https://api-v2-test.bytetrade.com/orders/2a6922304a976df6ac49fe2780a87d69ac674266)

Example:
```JavaScript
{
    "id":                "a7922889b77005bae42b48cd15db3849a1e89d4b", // string
    "txid":              "909108605661dfd3e6d85ae2a9faceb524dce733",   // tx_id in bytetrade
    "datetime":          "2017-08-17 12:42:48.000", // ISO8601 datetime of "timestamp" with milliseconds
    "timestamp":          1502962946216, // order placing/opening Unix timestamp in milliseconds
    "lastTradeTimestamp": 1502962956216, // Unix timestamp of the most recent trade on this order
    "status":     "closed",             // "open", "closed",  如果一个订单没有成交,而就被取消掉,通过此接口不会查询到 
    "symbol":     "68719476706",          // symbol Id
    "name":       "ETH/BTC",            // symbol name
    "type":       "limit",              // "market", "limit"
    "side":       "buy",                // "buy", "sell"
    "price":       "0.03413801",        // float price in quote currency
    "amount":      "0.001",             // ordered amount of base currency
    "filled":      "0.001",             // filled amount of base currency
    "remaining":   "0",                 // remaining amount to fill
    "cost":       "0.000034138432",     // "filled" * "price" (filling price used where available)
    "fee": {                            // fee info, if available
        "code": "32",                     // which currency the fee is (usually quote)
        "name": "BTC",
        "cost": "0",                    // the fee amount in that currency
        "rate": "0",                    // the fee rate (if available)
    }
}
```





#### GET /orders/trades Get detail match results
Request:

| Param   | required  | data type     | description    | default   | value range   |
| ------  | ----- | ------ | ------  | ----- | -------  |
| userid     | true  | string | userid    |       | Aquila, , ... |
| symbol     | false  | string | symbol    |       | 68719476706, 4294967297, ... |
| orderid    | false  | string | orderid    |       | a7922889b77005bae42b48cd15db3849a1e89d4b, , ... |
| since      | false  | int | timestamp in ms to get trades info, If since is not sent, the most recent trades info will be returned.|        ||
| limit      | false  | int | trade data size    |  100      |[1,100]|



Response:
```
matchresults info list
```
* [bytetrade history trades detail structure](https://api-v2.bytetrade.com/orders/trades?userid=bytetrade_token_swaper)
* [testnet bytetrade history trades detail structure](https://api-v2-test.bytetrade.com/orders/trades?userid=transfer_testnet)

Example:
```JavaScript
[
    {
        "id":           "3b185509047d385381fa1ec4d975ebb0d41c97c3",  // string trade id
        "txid":         "909108605661dfd3e6d85ae2a9faceb524dce733",  // tx_id in bytetrade
        "timestamp":    1502962946216,                               // Unix timestamp in milliseconds
        "datetime":     "2017-08-17 12:42:48.000",                   // ISO8601 datetime with milliseconds
        "symbol":       "4294967297",                                  // symbol
        "name":         "ETH/BTC",                                   // symbol name
        "order":        "d891f26f8cbc08e27434eb9ab9fb937ee1e7e438",  // string order id or undefined/None/null
        "type":         "limit",                                     // order type, "market", "limit" or undefined/None/null
        "side":         "sell",                                      // direction of the trade, "buy" or "sell"
        "takerOrMaker": "taker",                                     // string, "taker" or "maker"
        "price":        "0.00007412",                                // float price in quote currency
        "amount":       "27.29041663",                               // amount of base currency
        "cost":         "0.0020227656806156",                        // total cost (including fees), `price * amount`
        "fee":          {                                            // provided by exchange or calculated by ccxt
            "cost":  "0.0000016182125445",                           // float
            "code": "32",                                               // usually base currency for buys, quote currency for sells
            "name": "BTC",
            "rate": 0.002,                                           // the fee rate (if available)
        }
    }
]
```



#### GET /depositaddress Get deposit address
Request:

| Param   | required  | data type     | description    | default   | value range   |
| ------  | ----- | ------ | ------  | ----- | -------  |
| userid     | true  | string | userid    |       | Aquila, , ... |
| code     | false  | string | currency code    |       | 2, 3, ... |


Response:
```
deposit address
```
* [bytetrade depositaddress structure](https://api-v2.bytetrade.com/depositaddress?userid=gogogo)
* [testnet bytetrade depositaddress structure](https://api-v2-test.bytetrade.com/depositaddress?userid=transfer_testnet)

Example:
```JavaScript
[
    {
        "code": "2",                                                 // currency code
        "name": "ETH",
        "chainType":"ethereum",                                    // ethereum/naka/cmt/bitcoin
        "address": "0x10c03cde1395e8e1e7626b890384c9897f7f597b",   // address in terms of requested currency
        "tag": ""                                                  // tag / memo / paymentId for particular currencies (XRP, XMR, ...)
    }
]
```




#### GET /withdrawals Get withdrawals info
Request:

| Param   | required  | data type     | description    | default   | value range   |
| ------  | ----- | ------ | ------  | ----- | -------  |
| userid     | true  | string | userid    |       | Aquila, , ... |
| code     | false  | string | currency code    |       | 2, 3, ... |
| since      | false  | int | timestamp in ms to get withdrawal info, If since is not sent, the most recent withdrawal info will be returned.|        ||
| limit      | false  | int | withdraw data size    |  100      |[1,100]|


Response:
```
withdrawal list
```
* [bytetrade withdraw structure](https://api-v2.bytetrade.com/withdrawals?userid=gogogo)
* [testnet bytetrade withdraw structure](https://api-v2-test.bytetrade.com/withdrawals?userid=harvey1340)

Example:
```JavaScript
[
    {
      "id": "e523e01b778e377c9bbc3a883305409c3774efb1",                             
      "txid": "0xc42f1611d795cb5a9bda63af4a9fd28c7958a18d908bf1750ccfea9ace88d48f",                                                                   // 对应外部链上的转账信息,当前从listWithdraws没有找到这个,但是从区块浏览器中可以看到,需要确认下如何获取
      "timestamp": 1553134089103,                                                  
      "datetime": "2019-03-21T02:08:09.103Z",                                      
      "address": "0x32d74896f05204d1b6ae7b0a3cebd7fc0cd8f9c7",                   
      "tag": "",                                                                  
      "type": "withdrawal",                         
      "amount": 10,                                       
      "code": "3",     
      "name": "KCASH",                                                         
      "status": "succeed",                              
      "updated": 1553134584448,                          
      "fee": {                                   
        "code": "3",    
        "name": "KCASH",                      
        "cost": "0",                            
        "rate": "0"
      }
    }
]
```



#### GET /deposits Get deposit info
Request:

| Param   | required  | data type     | description    | default   | value range   |
| ------  | ----- | ------ | ------  | ----- | -------  |
| userid     | true  | string | userid    |       | Aquila, , ... |
| code     | false  | string | currency code    |       | 2, 3, ... |
| since      | false  | int | timestamp in ms to get deposit info, If since is not sent, the most recent deposit info will be returned.|  0      ||
| limit      | false  | int | deposit data size    |  100      |[1,100]|


Response:
```
deposit list
```
* [bytetrade deposit structure](https://api-v2.bytetrade.com/deposits?userid=gogogo)
* [testnet bytetrade deposit structure](https://api-v2-test.bytetrade.com/deposits?userid=harvey1340)

Example:
```JavaScript
[
    {
      "id": "7b52aeb2d8f624d16ef0473defdd8d39db057c02",                             
      "txid": "0xdfa9724b0f269a2b2eecd952c6b369320febce047938772fff6f129322bf632c",                                                             // 对应外部链上的转账信息,当前从listWithdraws没有找到这个,但是从区块浏览器中可以看到,需要确认下如何获取
      "timestamp": 1553134089103,                                                  
      "datetime": "2019-03-21T02:08:09.103Z",                       
      "address": "0x10c03cde1395e8e1e7626b890384c9897f7f597b",              
      "tag": "",                                                                  
      "type": "deposit",                         
      "amount": "0.01030928",                             
      "code": "2",   
      "name":"ETH",                                                                                               
      "status": "succeed",                              
      "updated": 1553134584448,                        
      "fee": {                                           
        "code": "2",    
        "name": "ETH",                       
        "cost": "0",                            
        "rate": "0"
      }
    }
]
```




#### GET /transfers Get transfer info
Request:

| Param   | required  | data type     | description    | default   | value range   |
| ------  | ----- | ------ | ------  | ----- | -------  |
| userid     | true  | string | userid    |       | Aquila, , ... |
| code     | false  | string | currency code    |       | 2, 3, ... |
| since      | false  | int | timestamp in ms to get transfer info, If since is not sent, the most recent transfer info will be returned.  |        ||
| limit      | false  | int | transfer data size    |  100      |[1,100]|


Response:
```
transfer list
```
* [bytetrade transfer structure](https://api-v2.bytetrade.com/transfers?userid=bytetrade_token_swaper)
* [testnet bytetrade transfer structure](https://api-v2-test.bytetrade.com/transfers?userid=transfer_testnet)

Example:
```JavaScript
[
    {
      "id": "8dd700fde3e0f947e4b52d72950a9fb3261c59d1",                    
      "timestamp": 1553134089103,                                           
      "datetime": "2019-03-21T02:08:09.103Z",                        
      "tag": "",                                                                 
      "type": "transfer",                         
      "amount": "-5",                                                             
      "to":"fly2020",                                                           
      "from":"gogogo",                                                            
      "code": "34",                                                         
      "name": "MT",                                           
      "status": "succeed",                                                 
      "updated": 1553134584448                                               
    }
]
```



#### POST /transaction Place an order
Request:

| Param   | required  | data type     | description    | default   | value range   |
| ------  | ----- | ------ | ------  | ----- | -------  |
| trObj     | true  | string | 签名及序列化后的创建订单的transaction    |       |  |


#### 其它说明
1. 订单被提交到链上后,会首先进行签名验证,验证无误后,返回提交成功的消息（注意,此时并不代表此订单被成功创建）,如果签名验证失败,则返回验证失败的消息;
2. 在真正上链前,会进行价格精度、数量精度、账户余额的等检查,如果检查通过,才能上链成功,此时才生成此订单对应的orderId;
3. 此订单具体情况可通过orders的相关接口进行查询.


**trObjj生成步骤:**

```javascript
    // 构造订单对象
    var ob  = {
        fee : 90000,                                            // 手续费
        creator: "user123",                                     // 操作人id
        side : 2,                                               // 1:卖,2:买
        order_type : 1,                                         // 1:limitOrder,2:marketOrder
        market_name : 68719476706,                            // 市场
        amount : 98765432100000000,                           // 数量(注意：该数值计算参考下面的转换说明)
        price : 123456780000000000,                           // 价格,市场价传"0"即可(注意：该数值计算参考下面的转换说明)
        now : Math.ceil(Date.now() / 1000),
        expiration: Math.ceil(Date.now() / 1000) + 10,          // 过期时间
        use_btt_as_fee: true,                                   // 是否使用btt作为手续费
        freeze_btt_fee: 270000                                  // 当use_btt_as_fee为true时,冻结的手续费数额
        };
    // 转换说明：
    // 上链数据只有整数,因此需要将满足小数点后位数精度要求的amount和price,分别按照currencies接口中basePrecision的要求转为整数,精度要求和转换方式如下：
    // (1) 精度要求：期望买入的amount以及买入时的price,小数点后位数,不能超过symbols接口返回的precision的amount和price中的精度;
    // (2) 在精度满足要求后,将amount和price变为整形数据：需要用amount和price分别乘以各自币种的10的basePrecision幂;
    // 假如当前市场是ETH/BTC,用户想以限价0.12345678901的价格购买0.0987654321个,从symbols接口中可知,对ETH/BTC交易对,amount的精度要求是10,price的精度要求是8;从currencies接口中可知,ETH和BTC的basePrecision都是18,则计算如下：
    // 用户输入的价格0.12345678901,小数点收的有效位数为11,超过了8,应进行截断修改为0.12345678; 用户想要购买的数量为0.0987654321个,小数点后有效位数是10,刚好不超过amount的精度要求;
    // 在进行上述处理后,将price 0.12345678*BTC的10的basePrecisio幂,得到上链price为123456780000000000,将amount 0.0987654321 *ETH的10的basePrecision幂,得到上链amount为98765432100000000.                                                                                                                            
    // 若以限价单进行买卖时,price都是对应交易对中的quote currency,amount都是对应交易中的base currency（以ETH/BTC为例,base currency是指ETH,quote currency是指BTC）
    // 若以市价单进行买卖,进行买操作时,amount对应的quote currency,进行卖操作时,amount对应的base currency.
    // 验证签名
    var tr = new bytetrade_js.TransactionBuilder();
    tr.validate_type = 0;
    tr.dapp = "";                                               // dapp name
    tr.add_type_operation( "order_create", ob );
    tr.timestamp = Math.ceil(Date.now() / 1000);
    tr.add_signer(privateKey);
    tr.finalize().then(() => {
    if (!tr.signed) { tr.sign(); }
    var tr_object = tr.toObject();

    trObject = JSON.stringify(tr_object);
    
    //然后将trObject参数POST到服务器transaction的endpoint即可.
```

#### POST /transaction Cancel an order
Request:

| Param   | required  | data type     | description    | default   | value range   |
| ------  | ----- | ------ | ------  | ----- | -------  |
| trObj     | true  | string | 签名及序列化后的取消订单的transaction    |       |  |

**trObj生成步骤:**

```javascript
    // 构造订单对象
    var ob  = {
        fee : 90000,                                            // 手续费
        creator: "user123",                                     // 操作人id
        order_id : "a7922889b77005bae42b48cd15db3849a1e89d4b",  // 订单id
        market_name : 68719476706                               // 订单市场
        };
 
    var tr = new bytetrade_js.TransactionBuilder();
    tr.validate_type = 0;
    tr.dapp = "";                                               // dapp name
    tr.add_type_operation( "order_cancel", ob );
    tr.timestamp = Math.ceil(Date.now() / 1000);
    tr.add_signer(privateKey);
    tr.finalize().then(() => {
    if (!tr.signed) { tr.sign(); }
    var tr_object = tr.toObject();

    trObject = JSON.stringify(tr_object);
    
    //然后将trObject参数POST到服务器transaction的endpoint即可.
```


#### POST /transaction Create a withdraw application
Request:

| Param   | required  | data type     | description    | default   | value range   |
| ------  | ----- | ------ | ------  | ----- | -------  |
| trObj     | true  | string | 签名及序列化后的创建订单的transaction    |       |  |

**trObj生成步骤:**

```javascript

    // 构建提币对象
    let tr = new Trbuilder()

    tr.add_type_operation("withdraw", ob)
    tr.dapp = "dapp";// dapp地址
    tr.propose({
        fee: 3000000000,
        proposaler: "address",
        expiration_time: Math.ceil(Date.now() / 1000),
        proposed_ops: []
    });

    tr.timestamp = Math.ceil(Date.now() / 1000);
    tr.validate_type = 0;

    tr.add_signer(privkey);
    // 本地验证签名
    tr.finalize().then(() => {
        if (!tr.signed) { tr.sign(); }
    var tr_object = tr.toObject();
    trObject = JSON.stringify(tr_object);
    //然后将trObject参数POST到服务器transaction的endpoint即可.
```




#### POST /transaction Create a transfer application
Request:

| Param   | required  | data type     | description    | default   | value range   |
| ------  | ----- | ------ | ------  | ----- | -------  |
| trObj     | true  | string | 签名及序列化后的创建订单的transaction    |       |  |

**trObj生成步骤:**

```javascript
    var ob={
       fee : 900000,                                            // 手续费
       from:"test001",                                          // 转出人id
       to:"test099",                                            // 接收人id
       asset_type:1,                                            // 资产id
       amount:12345678910000000                                 // 转出金额(注意：该数值计算参考下面的转换说明)
    }
    // 转换说明：
    // 上链数据只有整数,因此需要将满足小数点后位数精度要求的amount,按照currencies接口中basePrecision的要求转为整数,精度要求和转换方式如下：
    // (1) 精度要求：转账的amount小数点后位数,不能超过currencies接口中对应币的transferPrecision;
    // (2) 在精度满足要求后,将amount变为整形数据：需要用amount乘以currencies接口返回的币种的10的basePrecision幂;
    // 假如进行KCASH的转账,想转0.01234567891个KCASH,从currencies接口中,知道KCASH的basePrecision为18,transferPrecision为10,即转账的小数点后有效位数不能超过10, 
    // 而0.01234567891的有效位数为11,因此需要对其进行截断,得到0.0123456789,然后乘以10的basePrecision幂,得到上链amount为123456780000000000.
    var tr = new bytetrade_js.TransactionBuilder();
    tr.add_type_operation( "transfer", ob );
    tr.timestamp = Math.ceil(Date.now() / 1000);
    tr.validate_type = 0;
    tr.dapp = "Sagittarius";
    // 获取当前用户私钥对象
    tr.add_signer(privkey);
    // 本地验证签名
    tr.finalize().then(() => {
        if (!tr.signed) { tr.sign(); }
    var tr_object = tr.toObject();
    trObject = JSON.stringify(tr_object);
    //然后将trObject参数POST到服务器transaction的endpoint即可.
```

