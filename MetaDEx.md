Today is very common use exchanges to buy/sell bitcoins or altcoins. In general those exchanges sites are insecures and centralized (is needed to TRUST in a 3rd party). That's why the decentralized exchanges are appearing on scene as a more secure alternative. Users can control his keys and there's a decentralized and redundant database with all exchange data.
We call MetaDEx to the exchange that is used to sell/buy tokens on top of the betelgeuse protocol.

On this example Alice is going to sell fantasy tokens (property id = 3) in order to get dUSD tokens (property id = 4).
Important: We need BTG in the Alice address, and Bob adress to make the transactions, as always. This example was made on regtest.

Alice's address:mff8mzUwdD6xeH1RP4WcFcjiCkHhY952Y5
Bob's address:mkTPDEzoiFHQ54196HGcEYyovV9nxHPJvd.



### 1) Checking existance of token:

We assume somebody created the fantasy tokens, and dUSD tokens. We can check this on the list of properties using the command:

```
bgold-cli omni_listproperties
```
the output is:

```
[
  {
    "propertyid": 1,
    "name": "Betelgeuse",
    "category": "N/A",
    "subcategory": "N/A",
    "data": "The native and first token of OmniLayer Protocol, builded on top of Bitcoin Gold.",
    "url": "http://www.betelgeuse.org",
    "divisible": true
  },
  {
    "propertyid": 2,
    "name": "Test Betelgeuse",
    "category": "N/A",
    "subcategory": "N/A",
    "data": "The native and first  test token of OmniLayer Protocol, builded on top of Bitcoin Gold.",
    "url": "http://www.betelgeuse.org",
    "divisible": true
  },
  {
    "propertyid": 3,
    "name": "Fantasy",
    "category": "fantasy tokens",
    "subcategory": "Fantasy",
    "data": "token just for testing",
    "url": "www.fantasy.com",
    "divisible": true
  },
  {
    "propertyid": 4,
    "name": "dUSD",
    "category": "tokens",
    "subcategory": "dollars",
    "data": "",
    "url": "",
    "divisible": true
  }
]

```
we can check the property id for fantasy tokens (3) and the dUSD tokens (4).


### 2) Offering fantasy tokens

Alice wants to sell 1000 fantasy tokens for 10 dUSD (in other words, she is selling fantasy token at price 0.01 dUSD). She must check his balance first:

```
bgold-cli omni_getbalance "mff8mzUwdD6xeH1RP4WcFcjiCkHhY952Y5" 3
```
the output is:

```
{
  "balance": "1000",
  "reserved": "0"
}

```
Alice have 1000 fantasy tokens. Using the next command alice can sell his tokens:

```
./bgold-cli omni_sendtrade  "mff8mzUwdD6xeH1RP4WcFcjiCkHhY952Y5" 3 1000 4 10
```
The first argument is Alice's address, the second is the property id for tokens that she is selling (3), third argument is the amount of tokens that she is selling. The others arguments are the property id of the desired tokens (4) and the total amount of tokens that desired (on this case she wants 10 dUSD).
After confirmation of the block, we can see the "orderbook" for this property (3). The orderbook shows all the offers actives:

```
./bgold-cli omni_getorderbook 4
```

the output is:

```
[
  {
    "address": "mff8mzUwdD6xeH1RP4WcFcjiCkHhY952Y5",
    "txid": "1e5bf1a0cef1ebfd908bdd751bea906d99d3a337d5f873bdcb85a1256a05531c",
    "propertyidforsale": 3,
    "propertyidforsaleisdivisible": true,
    "amountforsale": "1000.00000000",
    "amountremaining": "1000.00000000",
    "propertyiddesired": 4,
    "propertyiddesiredisdivisible": true,
    "amountdesired": "10.00000000",
    "amounttofill": "10.00000000",
    "action": 1,
    "block": 108,
    "blocktime": 1551026209
  }
]
```

### 2) Offering dUSD tokens

Bob can see the Alice's offer, so he now can put another offer of dUSD tokens. But before that he must check his balance for dUSD:

```
bgold-cli omni_getbalance "mkTPDEzoiFHQ54196HGcEYyovV9nxHPJvd" 4
```
the output is:

```
{
  "balance": "10",
  "reserved": "0"
}

```
Bob have 10 dUSD, now he put his offer:

```
./bgold-cli omni_sendtrade  "mkTPDEzoiFHQ54196HGcEYyovV9nxHPJvd" 4 10 3 1000
```

After the confirmation of the block, there's a match between Alice and Bob offers, and the exchange of tokens happened.


### 2) Checking balances

After the confirmation of the block, Alices can see his new dUSD token (property id equal 3) on her balance:

```
./bgold-cli omni_getbalance "mff8mzUwdD6xeH1RP4WcFcjiCkHhY952Y5" 4
```
the output is:

```
{
  "balance": "10",
  "reserved": "0"
}
```
So she have now 10 dUSD. What happened with her fantasy tokens? :

```
./bgold-cli omni_getbalance "mff8mzUwdD6xeH1RP4WcFcjiCkHhY952Y5" 3
```
the output is:

```
{
  "balance": " 0",
  "reserved": "0"
}
```


Checking the Bob's balance for fantasy tokens:

```
./bgold-cli omni_getbalance "mkTPDEzoiFHQ54196HGcEYyovV9nxHPJvd" 3
```
the output is:

```
{
  "balance": "1000",
  "reserved": "0"
}
```

So he have now 1000 fantasy tokens. What happened with his dUSD?:

```
./bgold-cli omni_getbalance "mkTPDEzoiFHQ54196HGcEYyovV9nxHPJvd" 3
```
the output is:

```
{
  "balance": " 0",
  "reserved": "0"
}
```

The exchange is completed now. Of course, every participant can offer in different ways. Somebody can just offer a half of his tokens or maybe somebody can offer an amount of tokens at different unit price.

See more information here: https://github.com/OmniLayer/spec#sell-omni-protocol-coins-for-another-omni-protocol-currency

Watch the Tutorial: https://youtu.be/byWgraAgZx0
