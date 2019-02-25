Betelgeuse's DEx (be careful: this is not the MetaDEx) is used for people who wants to exchange tokens for BTGs. The seller just publish his offer, and then other participants can subscribe to it.

On this example Alice is going to sell 1000 fantasy tokens (property id=3) for 10 BTGs. Bob is going to accept this offer and pay to Alice the BTGs.
Important: We need BTG in the Alice address, and Bob adress to make the transactions, as always. This example was made on regtest.

Alice's address:mff8mzUwdD6xeH1RP4WcFcjiCkHhY952Y5    
Bob's address:mkTPDEzoiFHQ54196HGcEYyovV9nxHPJvd



### 1) Checking existance of token:

We assume somebody created the fantasy tokens. We can check this on the list of properties using the command:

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
  }
]

```
we can check the property id for fantasy tokens (3).


### 2) Offering fantasy tokens

Alice wants to sell 1000 fantasy tokens for 10 BTGs. She must check his balance first:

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
./bgold-cli omni_senddexsell "mff8mzUwdD6xeH1RP4WcFcjiCkHhY952Y5" 3 1000 2 30 0.00002980
```
The first argument is Alice's address, the second is the property id for tokens that she is selling (3), third argument is the amount of tokens that she is selling. The others arguments are the amount of BTGs desired, the payment window (in blocks) and the minimum fee accepted for the payment (the final step is send the BTGs to Alice's address).
After confirmation of the block, we can see the "active dex sells orderbook" made by Alice, with the command:

```
./bgold-cli omni_getactivedexsells "mff8mzUwdD6xeH1RP4WcFcjiCkHhY952Y5"
```

the output is:

```
[
  {
    "txid": "20633184b9cd635588cc972132b897a309c209f18cb7cf4ba935fb3cda941d4d",
    "propertyid": 3,
    "seller": "mff8mzUwdD6xeH1RP4WcFcjiCkHhY952Y5",
    "amountavailable": "1000.00000000",
    "bitcoindesired": "10.00000000",
    "unitprice": "0.01000000",
    "timelimit": 30,
    "minimumfee": "0.00002980",
    "amountaccepted": "0.00000000",
    "accepts": [
    ]
  }
]

```

### 3) Accepting the Offer

Bob can see the Alice's offer, so he now can suscribe to the offer using the command:

```
bgold-cli  omni_senddexaccept "mkTPDEzoiFHQ54196HGcEYyovV9nxHPJvd" "mff8mzUwdD6xeH1RP4WcFcjiCkHhY952Y5" 3 1000
```
The first argument is Bob's address, the second is Alice's address, third argument is the id of desired tokens (id of fantasy tokens = 3), finally we have the amount of tokens that he is buying.
After block confirmation we can check again the active sells in DEx (made by Alice):

```
./bgold-cli omni_getactivedexsells "mff8mzUwdD6xeH1RP4WcFcjiCkHhY952Y5"
```

the output is:

```
[
  {
    "txid": "20633184b9cd635588cc972132b897a309c209f18cb7cf4ba935fb3cda941d4d",
    "propertyid": 3,
    "seller": "mff8mzUwdD6xeH1RP4WcFcjiCkHhY952Y5",
    "amountavailable": "0.00000000",
    "bitcoindesired": "0.00000000",
    "unitprice": "0.01000000",
    "timelimit": 30,
    "minimumfee": "0.00002980",
    "amountaccepted": "0.00000000",
    "accepts": [
      {
        "buyer": "mkTPDEzoiFHQ54196HGcEYyovV9nxHPJvd",
        "block": 107,
        "blocksleft": 30,
        "amount": "1000.00000000",
        "amounttopay": "10.00000000"
      }
    ]
  }
]

```
We can see here the subscription of Bob to the Alice's offer. The final step is Pay the tokens.


### 4) Paying tokens

Now Bob MUST pay 10 BTGs to Alice's address but adding a "dust" output to the Exodus Address * ,only to signal that it's a special transaction (a payment of tokens). This can be done using for example, BTG raw transactions. (more details comming soon)

After the payment is completed, we can check Bob's balance for fantasy tokens:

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

*See more information here: https://github.com/OmniLayer/spec#purchase-mastercoins-with-bitcoins
