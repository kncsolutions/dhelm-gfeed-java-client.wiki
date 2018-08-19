To get the  last snapshot of  last snapshot of multiple symbols in a single call one of the following method can be called.
```java
public QuoteSnapshotList getQutoteSnapshot(String exchange
                         ,String [] instrumentIdentifiers) {
......
}
``` 
or
```java
public QuoteSnapshotList getQutoteSnapshot(String exchange,
                        String [] instrumentIdentifiers,
                     Map<String,String> optionalParams) {
......
}
``` 
The first one is for default settings and in the second one optional parameters can be passed.<br/> 
**The necessary parameters:**<br/>
- _**`exchange`**_ : The value must be from the list of exchanges which you can get by calling the [getSubscribedExchanges()](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Getting-the-list-for-subscribed-exchanges.)  method.<br/>
- _**`instrumentIdentifiers`**_ : You have to pass the array of identifiers for the instruments as a parameter. The identifier you can find by calling the [getAllInstruments(...)](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Get-instruments-listed-in-an--exchange) or [getSearchedInstruments(...)](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Search-instruments-with-keyword) methods.<br/>
Maximum 25 identifiers can be passed in a single call.<br/>
_**For the second variant of the method**_
- _**`optionalParams`**_ : <br/>
For the map which has to be passed as argument, the Keys of the <key,value> pairs are constants and predefined. <br/>
<u><b>The list of supported <key,value> pairs:</b></u><br>
1. **<Constants.PERIODICITY_KEY,periodicity>**<br/>
where periodicty must be from **_`{Constants.PERIODICITY_HOUR,Constants.PERIODICITY_MINUTE}`_** .<br/>
2.**<Constants.PERIOD_KEY,period>**<br/>
where period must be from **_`{"1","2","3",....}`_**.<br/>
>_**Example(A)**_
```java
GfeedClient gc=new GfeedClient("WEB_SOCKET_ENDPOINT_URL","API_KEY");
...................................................
String [] scrp=new String[] {"SBIN","BPCL","INFY"};
//Call with default settings.
QuoteSnapshotList qsl1=gc.gc.getQutoteSnapshot("NSE", scrp);
System.out.println(qsl1.quoteSnapshotList.get(0).toString());
Map<String,String> opq=new HashMap<String,String>();
opq.put(Constants.PERIODICTY_KEY, Constants.PERIODICITY_HOUR);
opq.put(Constants.PERIOD_KEY, "1");
//Call with optional parameters
QuoteSnapshotList qsl2=gc.gc.getQutoteSnapshot("NSE", scrp,opq);
System.out.println(qsl2.quoteSnapshotList.get(0).toString());

```
### The response structure
Both the variants of the `getQutoteSnapshot(...)` method returns `QuoteSnapshotList` which contains the following information.
1. _**`List<QuoteSnapshot> quoteSnapshotList`**_<br/>
It is a collection of items of type QuoteSnapshot. QuoteSnapshot contains following fields:<br/> 

| Variable Name | Type |
|:---:|:---:|
|  **_exchange_**  | String |
|  **_instrumentIdentifier_**   | String |
|  **_lastTradeTime_**   | long |
|  **_close_**   | double |
|  **_high_**   | double |
|  **_low_**   | double |
|  **_open_**   | double |
|  **_tradedQty_**   | int |
|  **_openInterest_**  | double |
>_**Example(B)**_<br/>
>To print the traded quantity of the first item in the `QuoteSnapshotList qsl1` of `Example(A)` use the following code:<br/>
>`System.out.println(qsl1.quoteSnapshotList.get(0).lastTradeTime);`

_**[NB:]**_<br/>
- The  **_lastTradeTime_**  and   **_serverTime_** is returned in unix timestamp.<br/>
To get the time in human readable format two methods are there.<br/>
```java
public String getLastTradedTime() {
......
}
```
This returns the last traded time in **_"yyyy-MM-dd'T'HH:mm:ss"_** format.<br/>
>_**Example(C)**_<br/>
>`System.out.println(qsl1.quoteSnapshotList.get(0).getLastTradedTime());`

2. _**`String message`**_<br/>
For a valid response the message will be equal to `Constants.SNAPSHOT_RESULT_MESSAGE`.