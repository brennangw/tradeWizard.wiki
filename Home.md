Welcome to the tradeWizard wiki for CRCS!

# CRCs

We have three CRC cards, Child Trade, Parent Trade and the trader account.

## Child Trade:
This represents the action of connecting to the exchange to query data and records the returned messages from the exchange. This collaborates with the parent trade as for each parent trade, we have child trades to process the complete parent trade.

### -Responsibilities
Connect/Send to exchange

Records message to and from exchange 

### -Collaborators
Parent Trade


## Parent Trade: 
This represents the action of creating the child trades for the parent trade. The created child trades are then sent to exchange to make an actual trade. Further, if a time is preset, it should stop sending the child trades to the exchange. Further the trader also has the option to stop sending child trades to the exchange. He can then perform the whole order in one bulk transaction or decide not to perform anything. This further collaborates with Child Trades as every parent trade has respective child trades for it. Further it also collaborates with Trader account to maintain a history of what is performed and by which trader.

###-Responsibilities 
Creates child trades and send them to the exchange

Stop sending child trades after a preset time

Stop sending trades if specially requested by the trader

###-Collaborators
Child Trades

Trader Account


##Trader Account:
This represents the trader account. The responsibilities include creating the parent trade, view the dashboard based on the trades being performed, edit user account details such as name, email. Also the trader has the control to start and stop the trade.This collaborates with Child Trades and Parent trade.


###-Responsibilities 
Creates parent trade

Access a nice data set based on the account’s trading

Change user account information (Name, Email, User Name)

Start a parent trade

Stop a parent trade from running

###-Collaborators
Child Trades

Parent Trade

