To get the last messages (Exchange Messages) related to the selected exchange the following method is there:<br/>
```java
public  ExchangeMessageResponse getExchangeMessage(String exchange) {
	.................
}
```
**The necessary parameters:**<br/>
- _**`exchange`**_ : The value must be from the list of exchanges which you can get by calling the [getSubscribedExchanges()](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Getting-the-list-for-subscribed-exchanges.)  method.<br/>
>_**Example**_<br/>
```java
GfeedClient gc=new GfeedClient("WEB_SOCKET_ENDPOINT_URL","API_KEY");
...................................................
ExchangeMessageResponse response=gc.getExchangeMessage("NSE");
System.out.println(reponse.exchangeMessage.get(0).toString());
```

### The response structure
The getExchangeMessage(...) method returns `ExchangeMessageResponse` which contains following information:<br/>
1. _**`ExchangeMessageRequest request`**_
2.  _**`List<ExchangeMessage> exchangeMessage`**_<br/>
It is the collection of exchange related messages and contains following fields:<br/>

| Variable Name | Type |
|:---:|:---:|
| **_serverUnixTimeStamp_** |long |
| **_identifier_** |String |
| **_exchangeMessage_** |String |
| **_messageType_** |String |

The `serverUnixTimeStamp` returns the server time in unixtimestamp. To get the time in human readable format call the `getServerTime()` method.<br/>
>_**Example**_<br/>
>`System.out.println(reponse.exchangeMessage.get(0).getServerTime());`<br/>
>`System.out.println(reponse.exchangeMessage.get(0).exchangeMessage);`<br/>

**[NB: For a valid response the value for _messageType_ will always be equal to `Constants.EXCHANGE_MESSAGES_ITEM_RESULT_MESSAGE` .]**

3. _**`String message`**_<br/>
For a validresponse  _**message**_ equals to `Constants.EXCHANGE_MESSAGES_RESULT_MESSAGE`.
