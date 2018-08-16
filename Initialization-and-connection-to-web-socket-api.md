The `GfeedClient` class is the main entry point to the **dhelm-gfeed-client** library.<br/>
To establish the connection with web socket api you have to create an instance of this class.<br/>
See the following sample:<br/>
**`GfeedClient gc=new GfeedClient("WEB SOCKET ENDPOINT URL","API KEY");`**<br/>

**"WEB SOCKET ENDPOINT URL"**-You will get on subscription.<br/>
**"API KEY"**-Your api key to connect to the web socket. 

On successful connection you will get **"Authentication Complete!"** message.
If there is an error during the connection, it will throw **WebSocketException** exception.
However, the system will automatically try to reconnect a number of times.

Once the connection has been successfully established, you can call different methods to get necessary data in formatted manner as per your subscription.
