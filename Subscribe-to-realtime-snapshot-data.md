To get market data on every predefined interval, you have to subscribe to real time snapshot data. In response it will return market data on every specified period. The method is:<br/>
```java
public SubscribeSnapshotResponse getRealTimeSnapshotData(String exchange,String instrumentIdentifier,
		String periodicity) {
	......................
}
```
or
```java
public SubscribeSnapshotResponse getRealTimeSnapshotData(String exchange,String instrumentIdentifier,
		 String periodicity,Map<String,Boolean> optionalParams) {
	.....................
}
```
**The necessary parameters:**<br/>
- _**`exchange`**_ : The value must be from the list of exchanges which you can get by calling the [getSubscribedExchanges()](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Getting-the-list-for-subscribed-exchanges.)  method.<br/>
- _**`instrumentIdentifier`**_ : You have to pass the identifier for the instrument as a parameter. The identifier you can find by calling the [getAllInstruments(...)](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Get-instruments-listed-in-an--exchange) or [getSearchedInstruments(...)](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Search-instruments-with-keyword) methods.<br/>
- _**`periodicity`**_ : The valid value is from the set _**{Constants.PERIODICITY_MINUTE,Constants.PERIODICITY_HOUR}**_.<br/>
In the second variant there is an optional parameter.<br/>
- _**`optionalParams`**_ : The _**<Key,value>**_ pair is <`Constants.UNSUBSCRIBE_KEY`,_**value**_><br/>
where value is either_**true**_ or _**false**_.
To unsubscribe use the _**true**_ value.<br/>

>_**Example**_<br>
```java
GfeedClient gc=new GfeedClient("WEB SOCKET ENDPOINT URL","API KEY");
...................................................
SubscribeSnapshotResponse  reponse = gc.getRealTimeSnapshotData("NSE","SBIN",Constants.PERIODICITY_MINUTE);
System.out.println(response.toString);
.........................
Map<String,Boolean> op=new HashMap<String,Boolean>();
op.put(Constants.UNSUBSCRIBE_KEY,true);
gc.getRealTimeSnapshotData("NSE","SBIN",Constants.PERIODICITY_MINUTE,op);
```
### The response structure
The getRealTimeSnapshotData(...) method returns `SubscribeSnapshotResponse`. It contains the following information.<br/>

| Variable Name | Type |
|:---:|:---:|
|  **_exchange_**  | String |
|  **_instrumentIdentifier_**   | String |
|  **_periodicity_**   | String |
|  **_lastTradeTime_**   | long |
|  **_tradedQty_**   | int |
|  **_close_**   | double |
|  **_high_**   | double |
|  **_low_**   | double |
|  **_open_**   | double |
|  **_openInterest_**  | double |
| **_message_** | String |

>**_Example_**<br/>
To print the last traded quantity of the instrument from the `reponse` in the above example use the following code:
```java
System.out.println(reponse.tradedQty);
```
_**[NB:]**_<br/>
- For a valid response the _**message**_ equals to `Constants.REAL_TIME_SNAPSHOT_RESULT_MESSAGE`.<br/>
- The  **_lastTradeTime_**  is returned in unix timestamp.<br/>
To get the time in human readable format use the following method.<br/>
```java
public String getLastTradedTime() {
......
}
```
This returns the last traded time in **_"yyyy-MM-dd'T'HH:mm:ss"_** format.<br/>
>_**Example**_<br/>
```java
System.out.println(response.getLastTradedTime());
```
# Changelog
Using version 1.0.1-SNAPSHOT, you have to use callback to stream real time snapshot data. Following methods are to be called for the purpose.<br/>
```java
public void streamRealTimeSnapshotData(String exchange,String instrumentIdentifier,
		String periodicity,OnSnapshotDataArrival onSnapshotDataArrival) {{
..................
}

```
or
```java
public void streamRealTimeSnapshotData(String exchange,String instrumentIdentifier,
		String periodicity,Map<String,Boolean> optionalParams,OnSnapshotDataArrival onSnapshotDataArrival) {

....................
}

```
**The necessary parameters:**<br/>
- _**`exchange`**_ : The value must be from the list of exchanges which you can get by calling the [getSubscribedExchanges()](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Getting-the-list-for-subscribed-exchanges.)  method.<br/>
- _**`instrumentIdentifier`**_ : You have to pass the identifier for the instrument as a parameter. The identifier you can find by calling the [getAllInstruments(...)](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Get-instruments-listed-in-an--exchange) or [getSearchedInstruments(...)](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Search-instruments-with-keyword) methods.<br/>
- _**`periodicity`**_ : The valid value is from the set _**{Constants.PERIODICITY_MINUTE,Constants.PERIODICITY_HOUR}**_.<br/>
In the second variant there is an optional parameter.<br/>
- _**`optionalParams`**_ : The _**<Key,value>**_ pair is <`Constants.UNSUBSCRIBE_KEY`,_**value**_><br/>
where value is either_**true**_ or _**false**_.
To unsubscribe use the _**true**_ value.
- _**`onRealtimeDataArrival`**_ : The callback for real time data message arrival.

>**_Example_**<br/>
```java
     GfeedClient gc=new GfeedClient(url,
			apikey);
	try {
		Thread.sleep(5000);
	 
    gc.streamRealTimeSnapshotData("NSE","SBIN",Constants.PERIODICITY_MINUTE,new OnSnapshotDataArrival(){
         @Override
         public void onSnapshotdataArrival(SubscribeSnapshotResponse response){
           System.out.println("-------SNAPSHOT DATA-------");
           System.out.println(response.toString());
         }
     });


```
The successful call to the api will fire the callback `OnSnapshotDataArrival()` and you will receive the response in ` onSnapshotdataArrival(SubscribeSnapshotResponse response)` as parameter. The response structure is same as previous.<br/>
[**NB:** The ` getRealTimeSnapshotData(..)` methods are not available in version 1.0.1-SNAPSHOT]