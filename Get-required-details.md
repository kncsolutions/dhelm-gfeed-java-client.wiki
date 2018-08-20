To extract  data in filtered way, certain details are necessary. E.g. to extract the listed instruments for an exchange in a filtered way, you have to pass certain [optional parameters](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Get-instruments-listed-in-an--exchange#get-filtered-list-of-instruments).<br/>
In this section, the guidelines to extract the valid values for optional parameters is described.<br/>
##### Table of Contents 
1. [Get Instrument Types](#get-instrument-types)
2. [Get Products](#get-products)
3. [Get Expiry Dates](#get-expiry-dates)
4. [Get Option Types](#get-option-types)
5. [Get Strike Prices](#get-strike-prices)
## Get Instrument Types
The instruments listed in an exchange might have **instrument type ** associated with it.E.g. _**OPTIDX, FUTIDX**_. To get the list of valid instrument types call the following method:
```java
public InstrumentTypesResponse getInstumentTypes(String exchange) {
......
}
```
**The necessary parameter:**<br/>
- _**`exchange`**_ : The value must be from the list of exchanges which you can get by calling the [getSubscribedExchanges()](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Getting-the-list-for-subscribed-exchanges.)  method.<br/>
>_**Example(A)**_
```java
GfeedClient gc=new GfeedClient("WEB_SOCKET_ENDPOINT_URL","API_KEY");
...................................................
InstrumentTypesResponse response=gc.getInstumentTypes("NFO");
System.out.println(response.instrumentTypes.get(0).instrumentType);
```
### The response structure
The `getInstumentTypes(<exchange>)` method returns _**`InstrumentTypesResponse`**_. It contains the following information:
1. _**`InstrumentTypeRequest instrumentsTypeRequest`**_<br/>
2. _**`List<InstrumentTypes> instrumentTypes`**_<br/>
It is the collection of items of _**`InstrumentTypes`**_ type. Each item in the collection may contain the following fields.

| Variable Name | Type |
|:---:|:---:|
| **_instrumentType_** |String |

3. _**`String message`**_<br/>
For a valid response the message must be equal to `Constants.INSTRUMENT_TYPES_RESULT_MESSAGE`.<br/>
[[Go to Top]](#table-of-contents)
## Get Products
To get the products for an exchange(e.g NIFTY) use the following methods:<br/>
** To get all the products:
```java
public ProductResponse getProducts(String exchange) {
..............
}
```
**The necessary parameter:**<br/>
- _**`exchange`**_ : The value must be from the list of exchanges which you can get by calling the [getSubscribedExchanges()](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Getting-the-list-for-subscribed-exchanges.)  method.<br/><br/>
** To get the product filtered by instrument type:
```java
public ProductResponse getProducts(String exchange,Map<String,String> optionalParams) {
....
}
```
**The necessary parameter:**<br/>
- _**`exchange`**_ : The value must be from the list of exchanges which you can get by calling the [getSubscribedExchanges()](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Getting-the-list-for-subscribed-exchanges.)  method.<br/>
- _**`params`**_ : <br/>
For the map which has to be passed as argument, the Keys of the <key,value> pairs are constants and predefined. <br/>
<u><b>The list of supported <key,value> pair:</b></u><br>
**<Constants.INSTRUMENT_TYPE_KEY,_**instrumentType**_>**<br/>
The value of _**instrumentType**_  must be from the list of exchanges which you can get by calling the [getInstrumentTypes(..)](#get-instrument-types) method.<br/>

>_**Example(B)**_
```java
GfeedClient gc=new GfeedClient("WEB_SOCKET_ENDPOINT_URL","API_KEY");
...................................................
ProductResponse response1=gc.getProducts("NFO");
System.out.println(response1.products.get(0).product);
..................................................
Map<String,String> op=new HashMap<String,String>();
op.put(Constants.INSTRUMENT_TYPE_KEY,"FUTIDX");
ProductResponse response2=gc.getProducts("NFO",op);
System.out.println(response2.products.get(0).product);
```
### The response structure
The `getProducts(...)` methods returns _**`ProductResponse`**_. It contains the following information:
1. _**` ProductRequest request`**_<br/>
2. _**`List<Products> products`**_<br/>
It is the collection of items of _**`Products`**_ type. Each item in the collection may contain the following fields.

| Variable Name | Type |
|:---:|:---:|
| **_product_** |String |

3. _**`String message`**_<br/>
For a valid response the message must be equal to `Constants.PRODUCT_RESULT_MESSAGE`.<br/>
[[Go to Top]](#table-of-contents)
## Get Expiry Dates
To get the expiry dates for different products of an exchange use the following methods:<br/>
** To get the expiry dates of all the products:
```java
public ExpiryDateResponse getExpiryDates(String exchange) {
.................
}

```
**The necessary parameter:**<br/>
- _**`exchange`**_ : The value must be from the list of exchanges which you can get by calling the [getSubscribedExchanges()](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Getting-the-list-for-subscribed-exchanges.)  method.<br/><br/>
** To get the filtered expiry dates:
```java
public ExpiryDateResponse getExpiryDates(String exchange,Map<String,String> optionalParams) {
....
}
```
**The necessary parameter:**<br/>
- _**`exchange`**_ : The value must be from the list of exchanges which you can get by calling the [getSubscribedExchanges()](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Getting-the-list-for-subscribed-exchanges.)  method.<br/>
- _**`optionalParams`**_ : <br/>
For the map which has to be passed as argument, the Keys of the <key,value> pairs are constants and predefined. <br/>
<u><b>The list of supported <key,value> pair:</b></u><br>
**<Constants.INSTRUMENT_TYPE_KEY,_**instrumentType**_>**<br/>
The value of _**instrumentType**_  must be from the list of instrumentTypes which you can get by calling the [getInstrumentTypes(..)](#get-instrument-types) method.<br/>
**<Constants.PRODUCT_TYPE_KEY,_**product**_>**<br/>
The value of _**product**_  must be from the list of products which you can get by calling the [getProducts(..)](#get-products) method.<br/>

>_**Example(C)**_
```java
GfeedClient gc=new GfeedClient("WEB_SOCKET_ENDPOINT_URL","API_KEY");
...................................................
ExpiryDateResponse response1=gc.getExpiryDates("NFO");
System.out.println(response2.dates.get(0).expirydate);
..................................................
Map<String,String> op=new HashMap<String,String>();
op.put(Constants.INSTRUMENT_TYPE_KEY,"FUTIDX");
ProductResponse response2=gc.getProducts("NFO",op);
System.out.println(response2.dates.get(0).expirydate);
```
### The response structure
The `getExpiryDates(...)` methods returns _**`ExpiryDateResponse`**_. It contains the following information:
1. _**`ExpiryDateRequest request`**_<br/>
2. _**`List<ExpiryDate> dates`**_<br/>
It is the collection of items of _**`ExpiryDate`**_ type. Each item in the collection may contain the following fields.

| Variable Name | Type |
|:---:|:---:|
| **_expirydate_** |String |

3. _**`String message`**_<br/>
For a valid response the message must be equal to `Constants.EXPIRY_DATE_RESULT_MESSAGE`.<br/>
[[Go to Top]](#table-of-contents)
## Get Option Types
To get the option types available use the following methods:<br/>
** To get all the option types for an exchange:
```java
public OptionTypeResponse getOptionTypes(String exchange) {
...........................
}

```
**The necessary parameter:**<br/>
- _**`exchange`**_ : The value must be from the list of exchanges which you can get by calling the [getSubscribedExchanges()](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Getting-the-list-for-subscribed-exchanges.)  method.<br/><br/>
** To get the  filtered option types:
```java
public OptionTypeResponse getOptionTypes(String exchange,Map<String,String> optionalParams) {
	..................
}

```
**The necessary parameter:**<br/>
- _**`exchange`**_ : The value must be from the list of exchanges which you can get by calling the [getSubscribedExchanges()](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Getting-the-list-for-subscribed-exchanges.)  method.<br/>
- _**`optionalParams`**_ : <br/>
For the map which has to be passed as argument, the Keys of the <key,value> pairs are constants and predefined. <br/>
<u><b>The list of supported <key,value> pair:</b></u><br>
**<Constants.INSTRUMENT_TYPE_KEY,_**instrumentType**_>**<br/>
The value of _**instrumentType**_  must be from the list of instrumentTypes which you can get by calling the [getInstrumentTypes(..)](#get-instrument-types) method.<br/>
**<Constants.PRODUCT_TYPE_KEY,_**product**_>**<br/>
The value of _**product**_  must be from the list of products which you can get by calling the [getProducts(..)](#get-products) method.<br/>
**<Constants.EXPIRY_DATE_KEY,_**expirydate**_>**<br/>
The value of _**expirydate**_  must be from the list of expirydates which you can get by calling the [getExpiryDates(..)](#get-expiry-dates) method.<br/>

>_**Example(D)**_
```java
GfeedClient gc=new GfeedClient("WEB_SOCKET_ENDPOINT_URL","API_KEY");
...................................................
OptionTypeResponse response1=gc.getOptionTypes("NFO");
System.out.println(response1.optionType.get(0).type);
..................................................
Map<String,String> op=new HashMap<String,String>();
op.put(Constants.INSTRUMENT_TYPE_KEY,"FUTIDX");
op.put(Constants.PRODUCT_KEY,"BANKNIFTY");
op.put(Constants.EXPIRY_DATE_KEY,"30AUG2018");
OptionTypeResponse response2=gc.getOptionTypes("NFO",op);
System.out.println(response1.optionType.get(0).type);
```
### The response structure
The `getOptionTypes(...)` methods returns _**`OptionTypeResponse`**_. It contains the following information:
1. _**`OptionTypeRequest request`**_<br/>
2. _**`List<OptionType> optionType`**_<br/>
It is the collection of items of _**`OptionType`**_ type. Each item in the collection may contain the following fields.

| Variable Name | Type |
|:---:|:---:|
| **_type_** |String |

3. _**`String message`**_<br/>
For a valid response the message must be equal to `Constants.OPTION_TYPE_RESULT_MESSAGE`.<br/>
[[Go to Top]](#table-of-contents)
## Get Strike Prices
To get all the strike prices use the following methods:<br/>
** To get all the option types for an exchange:
```java
public StrikePriceResponse getStrikePrices(String exchange) {
..............................
}


```
**The necessary parameter:**<br/>
- _**`exchange`**_ : The value must be from the list of exchanges which you can get by calling the [getSubscribedExchanges()](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Getting-the-list-for-subscribed-exchanges.)  method.<br/><br/>
** To get the  filtered option types:
```java
public StrikePriceResponse getStrikePrices(String exchange,Map<String,String> optionalParams) {
	...................
}


```
**The necessary parameter:**<br/>
- _**`exchange`**_ : The value must be from the list of exchanges which you can get by calling the [getSubscribedExchanges()](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Getting-the-list-for-subscribed-exchanges.)  method.<br/>
- _**`optionalParams`**_ : <br/>
For the map which has to be passed as argument, the Keys of the <key,value> pairs are constants and predefined. <br/>
<u><b>The list of supported <key,value> pair:</b></u><br>
**<Constants.INSTRUMENT_TYPE_KEY,_**instrumentType**_>**<br/>
The value of _**instrumentType**_  must be from the list of instrumentTypes which you can get by calling the [getInstrumentTypes(..)](#get-instrument-types) method.<br/>
**<Constants.PRODUCT_TYPE_KEY,_**product**_>**<br/>
The value of _**product**_  must be from the list of products which you can get by calling the [getProducts(..)](#get-products) method.<br/>
**<Constants.EXPIRY_DATE_KEY,_**expirydate**_>**<br/>
The value of _**expirydate**_  must be from the list of expirydates which you can get by calling the [getExpiryDates(..)](#get-expiry-dates) method.<br/>
**<Constants.OPTION_TYPE_KEY,_**optiontype**_>**<br/>
The value of _**optiontype**_  must be from the list of option types which you can get by calling the [getOptionTypes(..)](#get-option-types) method.<br/>


>_**Example(E)**_
```java
GfeedClient gc=new GfeedClient("WEB_SOCKET_ENDPOINT_URL","API_KEY");
...................................................
StrikePriceResponse response1=gc.getStrikePrices("NFO");
System.out.println(response1.prices.get(0).strikeprice);
..................................................
Map<String,String> op=new HashMap<String,String>();
op.put(Constants.INSTRUMENT_TYPE_KEY,"FUTIDX");
op.put(Constants.PRODUCT_KEY,"BANKNIFTY");
op.put(Constants.EXPIRY_DATE_KEY,"30AUG2018");
op.put(Constants.OPTION_TYPE_KEY,"CE");
StrikePriceResponse response2=gc.getStrikePrices("NFO",op);
System.out.println(response1.prices.get(0).strikeprice);
```
### The response structure
The `getStrikePrices(...)` methods returns _**`StrikePriceResponse`**_. It contains the following information:
1. _**`StrikePriceRequest request`**_<br/>
2. _**`List<StrikePrice> prices`**_<br/>
It is the collection of items of _**`StrikePrice`**_ type. Each item in the collection may contain the following fields.

| Variable Name | Type |
|:---:|:---:|
| **_strikeprice_** |String |

3. _**`String message`**_<br/>
For a valid response the message must be equal to `Constants.STRIKE_PRICES_RESULT_MESSAGE`.<br/>
[[Go to Top]](#table-of-contents)