To get the list of the instruments listed in an exchange, the following methods are avalilable:<br/>
### Get all instruments in an exchange.
**`public InstrumentResponse getAllInstruments(String exchange) {`**<br/>
  **`.......................`**<br/>
**`}`**<br/>
Here at the time of calling the method you just have to pass the value of the exchange. The value must be from the list of exchanges which you can get by calling the [getSubscribedExchanges()](https://github.com/kncsolutions/dhelm-gfeed-client/wiki/Getting-the-list-for-subscribed-exchanges.)  method.<br/>
Example.<br/>
**`InstrumentResponse ir=gc.getAllInstruments(l.exchanges.get(3).exchange);`**
		**`if(ir.instruments!=null){`**
			**`for(int i=0;i<ir.instruments.size();i++) {`**
				**`System.out.println(`**
					**`(i+1)+ "::Name : "+	ir.instruments.get(i).name+`**
					**`"  Symbol : "+	ir.instruments.get(i).tradeSymbol+`**
               **`" Identifier : "+	ir.instruments.get(i).identifier+`**
					**`"  Exchange : "+	ir.request.exchange							`**
						**`);`**
			**`}`**
**`}`**
