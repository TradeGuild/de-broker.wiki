# API

The de-broker service is only accessible via API, and so everything "functional" about it can be described as part of the API. Therefore this functional spec is more like an API spec.

This API will be documented using Swagger. This will allow for automatically generated, interactive documentation, as well as self-programming clients.

This API currently uses no authentication. If authentication is needed, `bitjws` will be used.

## Public Information

### Get Rates

path: `/rates/{market}`

Get the exchange rates (buy, sell, index) for the specified market pair.

### Get Network

path: `/network/{network}`

Get information about the broker's support for a transaction network. Information provided: supported/not, miner fee, minimum transaction, maximum deposit, maximum withdrawal.

### Quote Information

GET: `/quote/{max}/{currency}/{address}`

Return at most `max` quotes involving optional parameters `currency`, and `address` in descending chronological order.

All de-broker quotes are searchable, and this is a publicly accessible endpoint.

### Payment Address Information

GET: `/payaddress/{address}`

Return the payment address specified. Response will include: amount received, state (unconfirmed, confirmed), the Quote, and the Payment (if it exists). Use this to check if de-broker has received your payment yet.

All de-broker addresses are searchable, and this is a publicly accessible endpoint.

### Payment History

GET: `/payment/{max}/{currency}/{address}`

Return at most `max` payments involving optional parameters `currency`, and `address` in descending chronological order.

All de-broker payments are returned, and this is a publicly accessible endpoint.

## Actions

### Create Quote

POST: `/quote/`

Anyone should be able to get a Quote to convert one asset to another by sending some basic info to de-broker by an unauthenticated POST request.

1. User formulates QuoteRequest, including amount (either in or out), currencies, and destination address.
2. Broker responds with Quote, including payment address and amount to pay
3. User pays the amount to the address indicated
4. Broker receives the payment, and sends the agreed amount of the output currency to the destination address.

##### Time Limits

Users can optionally choose to lock in their exchange rate for a fixed period of time (configurable). If `fixed_rate` is true, and payment is received (can be unconfirmed) before the expiration time, then the exact amount promised will be received in return. If the transaction is sent after the expiration time, then the funds are returned to the user's refund address.
