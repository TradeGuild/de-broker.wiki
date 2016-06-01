Welcome to the de-broker wiki!

The best place to start learning about de-broker is to read the [Requirements](https://github.com/deginner/de-broker/wiki/Requirements), [Functional Spec](https://github.com/deginner/de-broker/wiki/Functional-Spec), and [Design Spec](https://github.com/deginner/de-broker/wiki/Design-Spec).

# Roadmap

### MVP (v 0.1.0)

The MVP de-broker will let users convert BTC, Dash, and USD to/from each other at guaranteed quoted prices. Users will not be required to authenticate to create a quote, to allow guest transactions. Either desw credit or transaction network (i.e. Bitcoin, Dash, Crypto Capital) payment should be accepted.

### Streaming (v 0.2.0)

Add a streaming API using bitjws-sockjs-server. Publish price data and transaction updates using websockets.

### Colored Coins (v 0.3.0)

To accommodate a number of assets and partners, colored coin support is a high priority.