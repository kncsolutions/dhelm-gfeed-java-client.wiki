## Get last quote of a single instrument.
The method to get last quote of a single instrument:
```java
public LastQuote getLastQuote(String exchange,String instrumentIdentifier) {
	..........
}
```
The necessary parameters:<br/>
_**`exchange`**_ : The value must be from the list of exchanges which you can get by calling the [getSubscribedExchanges()](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Getting-the-list-for-subscribed-exchanges.)  method.<br/>
_**`instrumentIdentifier`**_ : You have to pass the identifier for the instrument as a parameter. The identifier you can find by calling the [getAllInstruments(...)](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Get-instruments-listed-in-an--exchange) or [getSearchedInstruments(...)](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Search-instruments-with-keyword) methods.<br/>
>_**Example**_<br/>
```java
GfeedClient gc=new GfeedClient("WEB_SOCKET_ENDPOINT_URL","API_KEY");
...................................................
LastQuote lastQuote=gc.getLastQuote("NSE", "SBIN");
System.out.println(lastQuote.toString());
```
### The response structure
The getLastQuote(...) method returns `LastQuote` object. It consists of the following public members:<br/>

| Variable Name | Type |
|:---:|:---:|
|  exchange   | String |
|  instrumentIdentifier   | String |
|  lastTradeTime   | long |
|  serverTime   | long |
|  averageTradedPrice   | double |
|  buyprice   | double |
|  buyQty   | int |
|  close   | double |
|  high   | double |
|  low   | double |
|  ltp   | double |
|  lastTradedQty   | int |
|  open   | double |
|  openInterest  | double |
|  sellPrice  | double |
|  sellQty   | int |
|  totalQtyTraded   | long |
|  value   | double |
|  preOpen | boolean |
| message | String |
