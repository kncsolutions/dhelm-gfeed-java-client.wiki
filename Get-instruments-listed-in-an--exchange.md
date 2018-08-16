To get the list of the instruments listed in an exchange, the following methods are avalilable:<br/>
### Get all instruments in an exchange.
**`public InstrumentResponse getAllInstruments(String exchange) {`**<br/>
  **`.......................`**<br/>
**`}`**<br/>
Here at the time of calling the method you just have to pass the value of the exchange. The value must be from the list of exchanges which you can get by calling the [getSubscribedExchanges()](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Getting-the-list-for-subscribed-exchanges.)  method.<br/>
Example.<br/>
**`InstrumentResponse ir=gc.getAllInstruments(l.exchanges.get(3).exchange);`**<br/>
		**`if(ir.instruments!=null){`**<br/>
			**`for(int i=0;i<ir.instruments.size();i++) {`**<br/>
				**`System.out.println(`**<br/>
					**`(i+1)+ "::Name : "+	ir.instruments.get(i).name+`**<br/>
					**`"  Symbol : "+	ir.instruments.get(i).tradeSymbol+`**<br/>
               **`" Identifier : "+	ir.instruments.get(i).identifier+`**<br/>
					**`"  Exchange : "+	ir.request.exchange							`**<br/>
						**`);`**<br/>
			**`}`**<br/>
**`}`**<br/>
