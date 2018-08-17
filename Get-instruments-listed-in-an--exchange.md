To get the list of the instruments listed in an exchange, the following methods are avalilable:<br/>
### Get all instruments in an exchange.
```Java
public InstrumentResponse getAllInstruments(String exchange) {
  .......................
}
```
Here at the time of calling the method you just have to pass the value of the exchange. The value must be from the list of exchanges which you can get by calling the [getSubscribedExchanges()](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Getting-the-list-for-subscribed-exchanges.)  method.<br/>
>**_Example._**<br/>
```Java
GfeedClient gc=new GfeedClient("WEB SOCKET ENDPOINT URL","API KEY");
...................................................
InstrumentResponse ir=gc.getAllInstruments("NSE");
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
A word of caution is that, when calling this method it is going to dump really huge data set which might sometimes become difficult to handle. So, use this method only when necessary.
In another way you can get the list of instruments in an exchange in a filtered way.
### Get filtered list of instruments
```java
public InstrumentResponse getAllInstruments(String exchange,Map<String,String> optionalParameters) {
  ..........................
}
```
Here along with the valid exchange value[use [getSubscribedExchanges()](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Getting-the-list-for-subscribed-exchanges.) to see the valid values], you can pass some optional parameters to filter the response using Map. Here point to be noted is that, for the map which has to be passed as argument, the Keys of the <key,value> pairs are constants and predefined. The valid values can be obtained by calling other methods.<br/><br/>
<u><b>The list of supported <key,value> pairs:</b></u><br>
1. **<Constants.INSTRUMENT_TYPE_KEY,_instrument_type_value_>**<br/>
The valid values for _instrument_type_value_ can be found in the response of getInstumentTypes(...) method.
2. **<Constants.PRODUCT_KEY,_product_value_>**<br/>
The valid values for _product_value_ can be found in the response of getProducts(...) method.
3. **<Constants.OPTION_TYPE_KEY,_option_type_>**<br/>
The valid values for _option_type_ can be found in the response of getOptionTypes(...) method.
4. **<Constants.EXPIRY_DATE_KEY,_expiry_date_>**<br/>
The valid values for _expiry_date_ can be found in the response of getExpiryDates(...) method.
5. **<Constants.STRIKE_PRICE_KEY,_strike_price_>**<br/>
The valid values for _strike_price_ can be found in the response of getStrikePrices(...) method.<br/><br/>
<u><b>Sample optional parameters map</b></u><br/>
```java
Map<String,String> optionalParameters = new HashMap<String,String>();
optionalParameters.put(Constants.INSTRUMENT_TYPE_KEY, "FUTIDX");
optionalParameters.put(Constants.PRODUCT_KEY, "BANKNIFTY");
optionalParameters.put(Constants.OPTION_TYPE_KEY, "CE");
optionalParameters.put(Constants.EXPIRY_DATE_KEY, "30Aug2018");
optionalParameters.put(Constants.STRIKE_PRICE_KEY, "8000");
```

### The response structure
The return type of the  getAllInstruments(...) method consists of the following fields:<br/>
1. **`InstrumentRequest request`**<br/>
2. **`List<Instrument> instruments`**<br/>
This is the actual list of instruments where each element contains the following information. All are public fields.<br/>

| Variable Name | Type |
|:---:|:---:|
|  **_identifier_**   | String |
|  **_name_**   | String |
|  **_expiry_**   | String |
|  **_strikePrice_**   | double |
|  **_product_**   | String |
|  **_priceQuotationUnit_**   | String |
|  **_optionType_**   | String |
|  **_productMonth_**   | String |
|  **_underlyingAsset_**   | String |
|  **_underlyingAssetExpiry_**   | String |
|  **_indexName_**   | String |
|  **_tradeSymbol_**   | String |

<br/>

>**_Example_**<br/>
To print the identifier for the first instrument in the `instruments` List you an write
```java
InstrumentResponse ir=gc.getAllInstruments("NSE");
System.out.println(ir.instruments.get(0).identifier);
```

3. **`String responseMessage`**<br/>
The valid response equals to `Constants.INSTRUMENT_RESULT_RESPONSE`.


