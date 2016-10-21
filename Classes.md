# Classes for Trader Wizard

Following are the classes we have made use of.

##Child Trade: 
This class contains the following details. It contains all details related to a trade and sends that date to exchange. Details such as ETF traded, price, timestamp are all tracked here.


Child Trade
----------------
Message Sent

Message Received

ETF

Price

Time

Side

Quantity
_________________
Send to Exchange

##Parent Trade: 
This class contains details like ETF, Price, ec. This maintains a record of all corresponding child trades linked to a parent trade.

Parent Trade
------------------
ETF

Price

Start Time

Side

Quantity

Interval Length

Number of Intervals

Child Trades
____________________
Start Sending Child Trades

Stop Sending Child Trades

##Trader Account: 
This class contains details for the trader like name, email, username and the parent trades performed by the trader.Also the trader has control over starting trades, stopping trades and fetching data.

Trader Account
--------------------
Name

Email

Username

Parent Trades

isActive
____________________
Change Name

Change Email

Change User Name

Cancel Parent Trade

Create Parent Trade

Start a Parent Trade

Get data


Here is how the classes relate:
![Relational Diagram](https://docs.google.com/drawings/d/1fNbWIymJhu5P5YkZP7_WQRVeOnQuK7Qham9wDdtL1CQ/pub?w=502&amp;h=844)