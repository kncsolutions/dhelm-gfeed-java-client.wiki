You can get the list of instruments through manual search providing search keyword.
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
...................................
InstrumentResponse ir=gc.getSearchedInstruments("NSE", "SBIN");
if(ir.instruments!=null){
for(int i=0;i<ir.instruments.size();i++) {
    System.out.println(
	(i+1)+ "::Name : "+	ir.instruments.get(i).name+
	"  Symbol : "+	ir.instruments.get(i).tradeSymbol+
        " Identifier : "+	ir.instruments.get(i).identifier+
	"  Exchange : "+	ir.request.exchange
	);
   }
}
```
In the above example "SBIN" is the search keyword.<br/>
**[NB: The getSearchedInstruments(...) method will return maximum 20 results matching the search keyword]**
### The response structure
The return type of the getSearchedInstruments(...) method is `InstrumentResponse`.<br/>
It consists of the following fields.<br/>
1.**`InstrumentRequest request`**<br/>
2.**`List<Instrument> instruments`**<br/>
To get the details of the response visit [here](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Get-instruments-listed-in-an--exchange#the-response-structure).<br/>
3.**`String responseMessage`**<br/>
The valid response equals to `Constants.INSTRUMENT_SEARCH_RESULT_RESPONSE`.