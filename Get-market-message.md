To get the last messages (Market Messages) related to the selected exchange the following method is there:<br/>
```java
public MarketMessageResponse getMarketMessage(String exchange) {
	.................
}
```
**The necessary parameters:**<br/>
- _**`exchange`**_ : The value must be from the list of exchanges which you can get by calling the [getSubscribedExchanges()](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Getting-the-list-for-subscribed-exchanges.)  method.<br/>
>_**Example**_<br/>
```java
GfeedClient gc=new GfeedClient("WEB_SOCKET_ENDPOINT_URL","API_KEY");
...................................................
MarketMessageResponse response=gc.getMarketMessage("NSE");
System.out.println(reponse.marketMessage.get(0).toString());
```

### The response structure
The getMarketMessage(...) method returns `MarketMessageResponse` which contains following information:<br/>
1. _**`MarketMessageRequest request`**_
2.  _**`List<MarketMessage> marketMessage`**_
It is the collection of market related messages and contains following fields:<br/>

| Variable Name | Type |
|:---:|:---:|
| **_serverUnixTimeStamp_** |long |
| **_marketType_** |String |
| **_messageType_** |String |

The `serverUnixTimeStamp` returns the server time in unixtimestamp. To get the time in human readable format call the `getServerTime()` method.<br/>
>_**Example**_<br/>
>`System.out.println(reponse.marketMessage.get(0).getServerTime());`<br/>
>`System.out.println(reponse.marketMessage.get(0).marketType);`<br/>

**[NB: For a valid response the value for _messageType_ will always be equal to `Constants. MARKET_MESSAGES_ITEM_RESULT_MESSAGE` .]**

3. _**`String message`**_<br/>
For a validresponse  _**message**_ equals to `Constants.MARKET_MESSAGES_RESULT_MESSAGE`.
