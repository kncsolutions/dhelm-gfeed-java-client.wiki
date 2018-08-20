To get the list of subscribed exchanges, you have to call the following method:<br/>
```java
public ExchangeList getSubscribedExchanges() {
...................
}
```
Upon successful execution of this function, you will get the list of subscribed exchanges in formatted way.
>_**Example**_<br/>
```java
ExchangeList l=gc.getSubscribedExchanges();
for(int i=0;i<l.exchanges.size();i++) {
        System.out.println(l.exchanges.get(i).exchange);
     }
}
```
The values in the extracted list of exchanges<b>(in the above example  l.exchanges)</b> will be required to make calls to the api to get other data.<br/>
### Response Structure
The `getSubscribedExchanges()` method returns `ExchangeList`. It consists of the following information:
1. _**`List<Exchange> exchanges`**_<br/>
Each item in this collection contains the following information:<br/>

| Variable Name | Type |
|:---:|:---:|
| **_exchange_** |String |
2. _**`String message`**_<br/> 
For a valid response the message must be equal to `Constants.EXCHANGE_RESULT_MESSAGE`.<br/>
