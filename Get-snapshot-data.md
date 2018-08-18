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
- _**`instrumentIdentifier`**_ : You have to pass the identifier for the instrument as a parameter. The identifier you can find by calling the [getAllInstruments(...)](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Get-instruments-listed-in-an--exchange) or [getSearchedInstruments(...)](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Search-instruments-with-keyword) methods.<br/>
>_**Example**_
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