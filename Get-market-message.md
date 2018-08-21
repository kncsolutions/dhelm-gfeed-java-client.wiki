To get the last messages (Market Messages) related to the selected exchange the following method is there:<br/>
```java
public MarketMessageResponse getMarketMessage(String exchange) {
	.................
}
```java

>_**Example**_<br/>
```java
GfeedClient gc=new GfeedClient("WEB_SOCKET_ENDPOINT_URL","API_KEY");
...................................................
MarketMessageResponse response=gc.getMarketMessage("NSE");
System.out.println(reponse.marketMessage.get(0).toString());
```java