De-broker must provide three primary functional features. These are an API interface for creating and managing conversion quotes, transaction network integration for payments, and clearing against another exchange service. Of these, only the first is a significant code undertaking, as the other two are outsourced to desw and de-exchange-node, respectively.

![overview](http://i.imgur.com/SXm5ZQJ.jpg)

### Transaction Networks

Payments should be accepted and made using desw. This means that de-broker only needs to be aware of Transaction networks enough to let desw know what to do.

![wallet](http://i.imgur.com/DxiXCoC.jpg)

### Trade Clearing

To clear trades and avoid running out of one asset or another, de-broker expects to be integrated with an instance of de-exchange-node that it can place limit orders with.

![exchange](http://i.imgur.com/RuGx0Mp.jpg)

