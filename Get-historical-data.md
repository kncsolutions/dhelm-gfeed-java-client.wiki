The method to get historical data:
```java
public HistoricalDataResponse getHistoricalData(String exchange,
                                String instrumentIdentifier,
                                Map<String,String> params)
..........
}

```
**The necessary parameters:**<br/>
- _**`exchange`**_ : The value must be from the list of exchanges which you can get by calling the [getSubscribedExchanges()](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Getting-the-list-for-subscribed-exchanges.)  method.<br/>
- _**`instrumentIdentifier`**_ : You have to pass the identifier for the instrument as a parameter. The identifier you can find by calling the [getAllInstruments(...)](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Get-instruments-listed-in-an--exchange) or [getSearchedInstruments(...)](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Search-instruments-with-keyword) methods.<br/>
- _**`params`**_ : <br/>
For the map which has to be passed as argument, the Keys of the <key,value> pairs are constants and predefined. <br/>
<u><b>The list of supported <key,value> pairs:</b></u><br>
1. **<Constants.PERIODICITY_KEY,periodicity>**<br/>
where periodicty must be from **_`{Constants.PERIODICITY_TICK,Constants.PERIODICITY_MINUTE,Constants.PERIODICITY_HOUR,Constants.PERIODICITY_DAY,Constants.PERIODICITY_WEEK,Constants.PERIODICITY_MONTH}`_** .<br/>
2. **<Constants.FROM_KEY,from>**<br/>
where the value of from must be in the format _**yyyy-MM-dd**_ or _**yyyy-MM-dd'T'HH:mm:ss**_.<br/>
3. **<Constants.TO_KEY,to>**<br/>
where the value of from must be in the format _**yyyy-MM-dd**_ or _**yyyy-MM-dd'T'HH:mm:ss**_.<br/>
4. **<Constants.PERIOD_KEY,period>**<br/>
where period must be from **_`{"1","2","3",....}`_**.<br/>
This is an optional parameter. The default value is `"1"`. This is an optional parameter which can be applied to the periodicities **_`{Constants.PERIODICITY_MINUTE,Constants.PERIODICITY_HOUR,Constants.PERIODICITY_DAY}`_**.<br/>
5. **<Constants.MAX_KEY,max>**<br/>
This is also optional,where the value of max must be from **_`{"0","1","2","3",....}`_**.<br/>
It indicates the number of records to be fetched. Default value is "0", which implies that all the available records must be fetched.<br/> 
>_**Example(A)**_
```java
GfeedClient gc=new GfeedClient("WEB_SOCKET_ENDPOINT_URL","API_KEY");
...................................................
Map<String,String> ophist=new HashMap<String,String>();
ophist.put(Constants.PERIODICTY_KEY, Constants.PERIODICITY_DAY);
ophist.put(Constants.FROM_KEY, "2017-06-04");
ophist.put(Constants.TO_KEY, "2018-08-04");
HistoricalDataResponse hist=gc.getHistoricalData("NSE", "SBIN", ophist);
System.out.println(hist.historicalData.get(0).toString());

```
### The response structure
The `getHistoricalData(...)` returns `_**HistoricalDataResponse`**_. It contains the following information:<br/>