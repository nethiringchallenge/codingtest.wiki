# Order matching challenge


You need to implement an order matching system with command line interface.

### Basic scenario
Your application should take buy/sell orders with [price] [quantity] attributes, matching orders and generate trades using the following rules:
BUY - add buying order
SELL - add selling order.
Trade is processed automatically if there proper BUY orders and proper SELL orders and price of selling is less or equal price of buying. It is possible to partially process an order (e.g. order division). If there are equally profitable trades, the earliest order has a preference
LIST command will display orders and trades list. 
Order (BUY/SELL) should be displayed by capital letters with parameters after space.
TRADE should be displayed by capital letters with parameters after space.
Completed orders are not displayed. 

### Example 

BUY 90 100  order to buy 100 items for price 90

SELL 50 100 order to sell 50 items with price 100

SELL 50 110 - order to sell 110 items with price 50

TRADE 50 100 - automatic trade, buy 100 items with price 50

Sell order is executed.

There is one order exist in the marketplace to sell 10 items with price 50

Function check
trade-market.exe            
> BUY 150 500                
 OK                          
> BUY 250 100                
 OK                          
> SELL 200 250               
 OK                          
> LIST                       
BUY 150 500                  
SELL 200 150                 
TRADE 200 100                
>Buy 100                     
ERR                          
>SELL 100 100 100            
ERR      

             
### Advanced scenario:
- Input error handling.
- Command line with the ability to edit and handling of additional spaces.
- Command to clear trade history
