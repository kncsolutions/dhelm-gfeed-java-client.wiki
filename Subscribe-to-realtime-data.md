To get market data on every tick, you have to subscribe to real time data. In response it will return market data every tick. The method is:<br/>
```java
public SubscribeRealTimeResponse getRealTimeData(String exchange,String instrumentIdentifier) {
.......
}
```
or
```java
public SubscribeRealTimeResponse getRealTimeData(String exchange,String instrumentIdentifier,
		 Map<String,Boolean> optionalParams) {
	...................
}
```
**The necessary parameters:**<br/>
- _**`exchange`**_ : The value must be from the list of exchanges which you can get by calling the [getSubscribedExchanges()](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Getting-the-list-for-subscribed-exchanges.)  method.<br/>
- _**`instrumentIdentifier`**_ : You have to pass the identifier for the instrument as a parameter. The identifier you can find by calling the [getAllInstruments(...)](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Get-instruments-listed-in-an--exchange) or [getSearchedInstruments(...)](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Search-instruments-with-keyword) methods.<br/>
In the second variant there is an optional parameter.<br/>
- _**`optionalParams`**_ : The _**<Key,value>**_ pair is <`Constants.UNSUBSCRIBE_KEY`,_**value**_><br/>
where value is either_**true**_ or _**false**_.
To unsubscribe use the _**true**_ value.<br/>
>_**Example**_<br>
```java
GfeedClient gc=new GfeedClient("WEB SOCKET ENDPOINT URL","API KEY");
...................................................
SubscribeRealTimeResponse reponse = gc.getRealTimeData("NSE","SBIN");
System.out.println(response.toString);
.........................
Map<String,Boolean> op=new HashMap<String,Boolean>();
op.put(Constants.UNSUBSCRIBE_KEY,true);
gc.getRealTimeData("NSE","SBIN",op);
```

### The response structure
The getRealTimeData(...) method returns `SubscribeRealTimeResponse`. It contains the following information.<br/>

| Variable Name | Type |
|:---:|:---:|
|  **_exchange_**  | String |
|  **_instrumentIdentifier_**   | String |
|  **_lastTradeTime_**   | long |
|  **_serverTime_**   | long |
|  **_averageTradedPrice_**   | double |
|  **_buyprice_**   | double |
|  **_buyQty_**   | int |
|  **_close_**   | double |
|  **_high_**   | double |
|  **_low_**   | double |
|  **_ltp_**   | double |
|  **_lastTradedQty_**   | int |
|  **_open_**   | double |
|  **_openInterest_**  | double |
|  **_quotationLot_**  | int |
|  **_sellPrice_**  | double |
|  **_sellQty_**   | int |
|  **_totalQtyTraded_**   | long |
|  **_value_**   | double |
|  **_preOpen_** | boolean |
| **_message_** | String |

>**_Example_**<br/>
To print the last traded price of the instrument from the `reponse` in the above example use the following code:
```java
System.out.println(reponse.ltp);
```
_**[NB:]**_<br/>
- For a valid response the _**message**_ equals to `Constants.REAL_TIME_RESULT_MESSAGE`.<br/>
- The  **_lastTradeTime_**  and   **_serverTime_** is returned in unix timestamp.<br/>
To get the time in human readable format two methods are there.<br/>
```java
public String getLastTradedTime() {
......
}
public String getserverTime() {
........
}

```
This returns the last traded time in **_"yyyy-MM-dd'T'HH:mm:ss"_** format.<br/>
>_**Example**_<br/>
```java
System.out.println(response.getLastTradedTime());
System.out.println(response.getserverTime());
```

# Changelog
Using version 1.0.1-SNAPSHOT, you have to use callback to stream real time data. Following methods are to be called for the purpose.<br/>
```java
public void streamRealTimeData(String exchange,String instrumentIdentifier,OnRealtimeDataArrival onRealtimeDataArrival) {
..................
}

```
or
```java
public void streamRealTimeData(String exchange,String instrumentIdentifier,
		 Map<String,Boolean> optionalParams,OnRealtimeDataArrival onRealtimeDataArrival) {
....................
}

```
**The necessary parameters:**<br/>
- _**`exchange`**_ : The value must be from the list of exchanges which you can get by calling the [getSubscribedExchanges()](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Getting-the-list-for-subscribed-exchanges.)  method.<br/>
- _**`instrumentIdentifier`**_ : You have to pass the identifier for the instrument as a parameter. The identifier you can find by calling the [getAllInstruments(...)](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Get-instruments-listed-in-an--exchange) or [getSearchedInstruments(...)](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Search-instruments-with-keyword) methods.<br/>
In the second variant there is an optional parameter.<br/>
- _**`optionalParams`**_ : The _**<Key,value>**_ pair is <`Constants.UNSUBSCRIBE_KEY`,_**value**_><br/>
where value is either_**true**_ or _**false**_.
To unsubscribe use the _**true**_ value.<br/>
- _**`onRealtimeDataArrival`**_ : The callback for real time data message arrival.

>**_Example_**<br/>
```java
     GfeedClient gc=new GfeedClient(url,
			apikey);
	try {
		Thread.sleep(5000);
	 
     gc.streamRealTimeData("NSE","SBIN",new OnRealtimeDataArrival(){
         @Override
         public void onRealtimedataArrival(SubscribeRealTimeResponse response){
           System.out.println("-------REALTIME DATA-------");
           System.out.println(response.toString());
         }
     });

```
The successful call to the api will fire the callback `OnRealtimeDataArrival()` and you will receive the response in `onRealtimedataArrival(SubscribeRealTimeResponse response)` as parameter. The response structure is same as previous.<br/>
[**NB:** The `getRealTimeData(..)` methods are not available in version 1.0.1-SNAPSHOT]