## Get last quote of a single instrument.
The method to get last quote of a single instrument:
```java
public LastQuote getLastQuote(String exchange,String instrumentIdentifier) {
	..........
}
```
**The necessary parameters:**<br/>
- _**`exchange`**_ : The value must be from the list of exchanges which you can get by calling the [getSubscribedExchanges()](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Getting-the-list-for-subscribed-exchanges.)  method.<br/>
- _**`instrumentIdentifier`**_ : You have to pass the identifier for the instrument as a parameter. The identifier you can find by calling the [getAllInstruments(...)](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Get-instruments-listed-in-an--exchange) or [getSearchedInstruments(...)](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Search-instruments-with-keyword) methods.<br/>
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
|  **_sellPrice_**  | double |
|  **_sellQty_**   | int |
|  **_totalQtyTraded_**   | long |
|  **_value_**   | double |
|  **_preOpen_** | boolean |
| **_message_** | String |

>**_Example_**<br/>
To print the last traded price of the instrument from the `lastQuote` in the above example use the following code:
```java
System.out.println(lastQuote.ltp);
```

_**[NB:]**_<br/>
- For a valid response the _**message**_ equals to `Constants.LAST_QUOTE_RESULT_MESSAGE`.<br/>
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
System.out.println(lastQuote.getLastTradedTime());
System.out.println(lastQuote.getserverTime());
```
## Get last quote of multiple instruments.
The method to get last quote of multiple instruments in one call:
```java
public LastQuoteList getLastQuoteList(String exchange,String [] instrumentIdentifiers) {
.......
}
```
The necessary parameters:<br/>
_**`exchange`**_ : The value must be from the list of exchanges which you can get by calling the [getSubscribedExchanges()](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Getting-the-list-for-subscribed-exchanges.)  method.<br/>
_**`instrumentIdentifiers`**_ : You have to pass the array of  identifiers for the instruments as a parameter. The identifier you can find by calling the [getAllInstruments(...)](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Get-instruments-listed-in-an--exchange) or [getSearchedInstruments(...)](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Search-instruments-with-keyword) methods.<br/>
**[NB: The last quote for maximum 25 instruments can be retrieved in one call.]**<br/>
>_**Example**_<br/>
```java
GfeedClient gc=new GfeedClient("WEB_SOCKET_ENDPOINT_URL","API_KEY");
...................................................
String [] scrp=new String[] {"SBIN","BPCL","INFY"};
LastQuoteList lastQuotes=gc.getLastQuoteList("NSE", scrp));
System.out.println(lastQuotes.lastQuotes.get(0).toString());
```
### The response structure
The successful execution of this `getLastQuoteList(...)` method will return the `LastQuoteList` which will contain the following information:
1. _**`List<LastQuote> lastQuotes`**_<br/>
In this list each individual item will contain the `LastQuote` details of the corresponding instrument. For `LastQuote` details see [here](#the-response-structure).
2. _**`String message`**_<br/>
In a valid response the message should be equal to `Constants.LAST_QUOTE_ARRAY_RESULT_MESSAGE`.