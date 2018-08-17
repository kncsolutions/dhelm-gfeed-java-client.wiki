To search for instruments with given keyword, you have to call the method 
```java
public InstrumentResponse getSearchedInstruments(String exchange,String searchKey) {
.............
}

```
To call this method you  have to pass the value of the exchange. The value must be from the list of exchanges which you can get by calling the [getSubscribedExchanges()](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Getting-the-list-for-subscribed-exchanges.)  method.<br/>
>Example.<br/>
```java
GfeedClient gc=new GfeedClient("WEB SOCKET ENDPOINT URL","API KEY");
gc.getSearchedInstruments("NSE", "SBIN");
```