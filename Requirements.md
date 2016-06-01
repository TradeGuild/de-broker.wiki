The de-broker project will let API users convert one asset to another, using approved transaction networks. The general concept is an API-only service with the conversion functionality of [Coinapult](https://coinapult.com), [Shapeshift](https://shapeshift.io) or Coinbase. Similar to Shapeshift, guests will be able to complete transactions without registration, using public blockchain transactions.

![overview](http://i.imgur.com/SXm5ZQJ.jpg)

Fixed price quotes should be provided upon user request, which are valid for a limited period of time. If the user initiates a payment within the time window, the quote is considered valid, even if the transaction takes longer to confirm. No funds will be sent out until confirmations are received, however.

Both a bitjws and [Swagger](http://swagger.io) REST API, as well as a streaming websocket API should be provided.