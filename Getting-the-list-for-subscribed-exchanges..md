To get the list of subscribed exchanges, you have to call the following method:<br/>
**`public ExchangeList getSubscribedExchanges() {`**<br/>
**`...................`**<br/>
**`}`**<br/>

Upon successful execution of this function, you will get the list of subscribed exchanges by you in formatted way.
One example for calling the method:<br/>
**`ExchangeList l=gc.getSubscribedExchanges();`**<br/>
 **`for(int i=0;i<l.exchanges.size();i++) {`**<br/>
        **`System.out.println(l.exchanges.get(i).exchange);`**<br/>
     **` }`**<br/>

To interpret the output, see the model class description for **`ExchangeList`** and **`Exchange`**.
