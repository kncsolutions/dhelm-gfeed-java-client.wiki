To get the list of subscribed exchanges, you have to call the following method:<br/>
**`public ExchangeList getSubscribedExchanges() {`**<br/>
**`...................`**<br/>
**`}`**<br/>

Upon successful execution of this function, you will get the list of subscribed exchanges in formatted way.
One example usage for the method:<br/>
**`ExchangeList l=gc.getSubscribedExchanges();`**<br/>
 **`for(int i=0;i<l.exchanges.size();i++) {`**<br/>
        **`System.out.println(l.exchanges.get(i).exchange);`**<br/>
     **` }`**<br/>
The values in the extracted list of exchanges<b>(in the above example  l.exchanges)</b> will be required to make calls to the api to get other data.<br/>
For more information on the structure of the output, see the model class description for **`ExchangeList`** and **`Exchange`**.
