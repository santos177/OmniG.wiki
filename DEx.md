Betelgeuse's DEx (be careful: this is not the MetaDEx) is used for people who wants to exchange tokens for BTGs. The seller just publish his offer, and then other participants can subscribe to it.

On this example Alice is going to sell 1000 fantasy tokens (property id=3) for 2 BTGs. Bob is going to accept this offer and pay to Alice the BTGs.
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

Alice wants to sell 1000 fantasy tokens for 2 BTGs. She must check his balance first:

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
    "unitprice": "0.002000000",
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
./bgold-cli  omni_senddexaccept "mkTPDEzoiFHQ54196HGcEYyovV9nxHPJvd" "mff8mzUwdD6xeH1RP4WcFcjiCkHhY952Y5" 3 1000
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
    "unitprice": "0.00200000",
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

Now Bob MUST pay 10 BTGs to Alice's address but adding a "dust" output to the Exodus Address * ,only to signal that it's a special transaction (a payment of tokens). This can be done using for example, "sendmany" comand, or maybe a raw transaction.

4.1) Using send many:

The easy way is just the command sendmany. Note: only in this example exodus address is mii868jdhz5KcnQJLGam8X5d4iaxF6DHc9 :

```
./bgold-cli  sendmany 'here we put the Bob's address account' ${"mff8mzUwdD6xeH1RP4WcFcjiCkHhY952Y5": 2, "mkTPDEzoiFHQ54196HGcEYyovV9nxHPJvd": 0.98, "mii868jdhz5KcnQJLGam8X5d4iaxF6DHc9":0.001}
```
the output is :

```
4d77d4cbed8740ba0c489ce7e15e161e6b590cc4c9c27dfc75fade3587e6be7f
```

Then you can decode this transaction (to see details) and just wait for confirmation:

```
./bgold-cli gettransaction "4d77d4cbed8740ba0c489ce7e15e161e6b590cc4c9c27dfc75fade3587e6be7f" 1
```
the output is:

```
{
  "txid": "4d77d4cbed8740ba0c489ce7e15e161e6b590cc4c9c27dfc75fade3587e6be7f",
  "hash": "4d77d4cbed8740ba0c489ce7e15e161e6b590cc4c9c27dfc75fade3587e6be7f",
  "version": 2,
  "size": 293,
  "vsize": 293,
  "locktime": 107,
  "vin": [
    {
      "txid": "12b2440df829fc49679360121616d8e734dcdd94e5c470458fcd17439e9c2368",
      "vout": 1,
      "scriptSig": {
        "asm": "304402206bcbcf0ddb725ceec2af211450aed48988b77d6c3841fc791cc301214f10db1b0220131094021e3566a8b99d803f7c71c1b8c546a708b54f13b30cd629cae492442e[ALL|FORKID] 03d330404ffbcab430015575cca19be4ccccc8c50287708b631686352cb2525020",
        "hex": "47304402206bcbcf0ddb725ceec2af211450aed48988b77d6c3841fc791cc301214f10db1b0220131094021e3566a8b99d803f7c71c1b8c546a708b54f13b30cd629cae492442e412103d330404ffbcab430015575cca19be4ccccc8c50287708b631686352cb2525020"
      },
      "sequence": 4294967294
    }
  ],
  "vout": [
    {
      "value": 0.01878532,
      "n": 0,
      "scriptPubKey": {
        "asm": "OP_DUP OP_HASH160 70f71670add5c1b1a3ba655c6be09bcb39c2536b OP_EQUALVERIFY OP_CHECKSIG",
        "hex": "76a91470f71670add5c1b1a3ba655c6be09bcb39c2536b88ac",
        "reqSigs": 1,
        "type": "pubkeyhash",
        "addresses": [
          "mqpFyVPxbmHbCBg96mRnq3QMRHfBDdXrzT"   /*An Bob's change address */
        ]
      }
    },
    {
      "value": 2.00000000,
      "n": 1,
      "scriptPubKey": {
        "asm": "OP_DUP OP_HASH160 d67ebdd4e14feda78c66bc78b477a26b74d0e54d OP_EQUALVERIFY OP_CHECKSIG",
        "hex": "76a914d67ebdd4e14feda78c66bc78b477a26b74d0e54d88ac",
        "reqSigs": 1,
        "type": "pubkeyhash",
        "addresses": [
          "mff8mzUwdD6xeH1RP4WcFcjiCkHhY952Y5"   /* Alice's address */
        ]
      }
    },
    {
      "value": 0.98000000,
      "n": 2,
      "scriptPubKey": {
        "asm": "OP_DUP OP_HASH160 db380be90fb461a041fc7da80715faf7fc4549a5 OP_EQUALVERIFY OP_CHECKSIG",
        "hex": "76a914db380be90fb461a041fc7da80715faf7fc4549a588ac",
        "reqSigs": 1,
        "type": "pubkeyhash",
        "addresses": [
          "mkTPDEzoiFHQ54196HGcEYyovV9nxHPJvd"  /* Bob's address */
        ]
      }
    },
    {
      "value": 0.00100000,
      "n": 3,
      "scriptPubKey": {
        "asm": "OP_DUP OP_HASH160 06bb75900b917b3d5f3ceb553ab54f1a901c84d5 OP_EQUALVERIFY OP_CHECKSIG",
        "hex": "76a91406bb75900b917b3d5f3ceb553ab54f1a901c84d588ac",
        "reqSigs": 1,
        "type": "pubkeyhash",
        "addresses": [
          "mii868jdhz5KcnQJLGam8X5d4iaxF6DHc9"   /* Exodus address */
        ]
      }
    }
  ],
  "hex": "020000000168239c9e4317cd8f4570c4e594dddc34e7d816161260936749fc29f80d44b212010000006a47304402206bcbcf0ddb725ceec2af211450aed48988b77d6c3841fc791cc301214f10db1b0220131094021e3566a8b99d803f7c71c1b8c546a708b54f13b30cd629cae492442e412103d330404ffbcab430015575cca19be4ccccc8c50287708b631686352cb2525020feffffff0404aa1c00000000001976a91470f71670add5c1b1a3ba655c6be09bcb39c2536b88ac00c2eb0b000000001976a914d67ebdd4e14feda78c66bc78b477a26b74d0e54d88ac805cd705000000001976a914db380be90fb461a041fc7da80715faf7fc4549a588aca0860100000000001976a91406bb75900b917b3d5f3ceb553ab54f1a901c84d588ac6b000000"
}
```
Bob now needs just to wait for confirmation.


4.2) Using raw transaction, first we need to check our unspents:

```
./bgold-cli listunspent 1 99999 "["mkTPDEzoiFHQ54196HGcEYyovV9nxHPJvd"]"
```
the output is:

```
[
  {
    "txid": "fe67ca936993bd4a069d0694d840e720364b7a1de78550f612183a39bf64e0c1",
    "vout": 0,
    "address": "mkTPDEzoiFHQ54196HGcEYyovV9nxHPJvd",
    "account": "",
    "scriptPubKey": "76a914c1bfaa56c7d5b08df559799f3c5b7daa0b04bfe488ac",
    "amount": 2.99995709,
    "confirmations": 1,
    "spendable": true,
    "solvable": true,
    "safe": true
  }
]

```
Bob have 2.99995709 BTG to spent, it's enough to pay the fantasy tokens. Now he can create this raw transaction:

```
./bgold-cli createrawtransaction '[{"txid":"fe67ca936993bd4a069d0694d840e720364b7a1de78550f612183a39bf64e0c1","vout":0}]'     {"mff8mzUwdD6xeH1RP4WcFcjiCkHhY952Y5": 2, "mkTPDEzoiFHQ54196HGcEYyovV9nxHPJvd": 0.98,\""$EXODUS"\":0.001}
```
We can check here how Bob send 2 BTG to Alice, 0.98 to himself, and 0.001 to Exodus address (only in this example exodus address is mii868jdhz5KcnQJLGam8X5d4iaxF6DHc9), wich deppends of the network (if we are working on testnet or mainet). The rest of money is fee (0.00995709 BTGs)

the output is:

```
0200000001c1e064bf393a1812f65085e71d7a4b3620e740d894069d064abd936993ca67fe0000000000ffffffff0300c2eb0b000000001976a9146f92f306a1e4c85d5e5e0cc3f8a2efd8f15f638a88ac805cd705000000001976a914c1bfaa56c7d5b08df559799f3c5b7daa0b04bfe488aca0860100000000001976a9143fb3ee4d3d76eee721816e92eecad5e36accadfa88ac00000000
```
Then is needed to sign the transaction (using the previous output):

```
./bgold-cli signrawtransaction "0200000001c1e064bf393a1812f65085e71d7a4b3620e740d894069d064abd936993ca67fe0000000000ffffffff0300c2eb0b000000001976a9146f92f306a1e4c85d5e5e0cc3f8a2efd8f15f638a88ac805cd705000000001976a914c1bfaa56c7d5b08df559799f3c5b7daa0b04bfe488aca0860100000000001976a9143fb3ee4d3d76eee721816e92eecad5e36accadfa88ac00000000"
the output is:
```

```
{
  "hex": "0200000001c1e064bf393a1812f65085e71d7a4b3620e740d894069d064abd936993ca67fe000000006a473044022002a95ff3a8b07a4e7616658e1b7821dd502b87e9fbaa487ce103f7cc6b6623fe02200ed5af34111998e495339877efa3df8a889c2e30397b48b7841d896d4bef3f66412102cd16ae17c5116f8075af983bd03905d79c6fc29e18fe7b054bc5b09cc33adc90ffffffff0300c2eb0b000000001976a9146f92f306a1e4c85d5e5e0cc3f8a2efd8f15f638a88ac805cd705000000001976a914c1bfaa56c7d5b08df559799f3c5b7daa0b04bfe488aca0860100000000001976a9143fb3ee4d3d76eee721816e92eecad5e36accadfa88ac00000000",
  "complete": true
}

```
Finally the transaction is sended (using the previous hex):

```
./bgold-cli sendrawtransaction "0200000001c1e064bf393a1812f65085e71d7a4b3620e740d894069d064abd936993ca67fe000000006a473044022002a95ff3a8b07a4e7616658e1b7821dd502b87e9fbaa487ce103f7cc6b6623fe02200ed5af34111998e495339877efa3df8a889c2e30397b48b7841d896d4bef3f66412102cd16ae17c5116f8075af983bd03905d79c6fc29e18fe7b054bc5b09cc33adc90ffffffff0300c2eb0b000000001976a9146f92f306a1e4c85d5e5e0cc3f8a2efd8f15f638a88ac805cd705000000001976a914c1bfaa56c7d5b08df559799f3c5b7daa0b04bfe488aca0860100000000001976a9143fb3ee4d3d76eee721816e92eecad5e36accadfa88ac00000000"
```

the output is:

```
5903317276cb628c1d757b0a121f9c5c85ae158d02fbfbf312dbdaba0f6855ca
```

If the transaction is decoded we can see the details:

```
./bgold-cli getrawtransaction "5903317276cb628c1d757b0a121f9c5c85ae158d02fbfbf312dbdaba0f6855ca" true
```
the output is:

```
{
  "txid": "5903317276cb628c1d757b0a121f9c5c85ae158d02fbfbf312dbdaba0f6855ca",
  "hash": "5903317276cb628c1d757b0a121f9c5c85ae158d02fbfbf312dbdaba0f6855ca",
  "version": 2,
  "size": 259,
  "vsize": 259,
  "locktime": 0,
  "vin": [
    {
      "txid": "fe67ca936993bd4a069d0694d840e720364b7a1de78550f612183a39bf64e0c1",
      "vout": 0,
      "scriptSig": {
        "asm": "304402203bb560f3991471a0f29a6b4c0cfe5528817f2446ded3917dff50297fad0b1a100220243ab5b627e1e805a5b4371a5d6f9e8b2be7a4f0fdc2250bc48711803a5133ed[ALL|FORKID] 02755b917aa8ceac36a9519b3f035820ef408211f624f04143f9f51e59f4959c9e",
        "hex": "47304402203bb560f3991471a0f29a6b4c0cfe5528817f2446ded3917dff50297fad0b1a100220243ab5b627e1e805a5b4371a5d6f9e8b2be7a4f0fdc2250bc48711803a5133ed412102755b917aa8ceac36a9519b3f035820ef408211f624f04143f9f51e59f4959c9e"
      },
      "sequence": 4294967295
    }
  ],
  "vout": [
    {
      "value": 2.00000000,
      "n": 0,
      "scriptPubKey": {
        "asm": "OP_DUP OP_HASH160 0bbd67acfcf027b602704351f85fb6cc21ea17d4 OP_EQUALVERIFY OP_CHECKSIG",
        "hex": "76a9140bbd67acfcf027b602704351f85fb6cc21ea17d488ac",
        "reqSigs": 1,
        "type": "pubkeyhash",
        "addresses": [
          "mff8mzUwdD6xeH1RP4WcFcjiCkHhY952Y5"
        ]
      }
    },
    {
      "value": 0.98000000,
      "n": 1,
      "scriptPubKey": {
        "asm": "OP_DUP OP_HASH160 af438d6f1ee03bd432f90fb8891a06d794f343a2 OP_EQUALVERIFY OP_CHECKSIG",
        "hex": "76a914af438d6f1ee03bd432f90fb8891a06d794f343a288ac",
        "reqSigs": 1,
        "type": "pubkeyhash",
        "addresses": [
          "mkTPDEzoiFHQ54196HGcEYyovV9nxHPJvd"
        ]
      }
    },
    {
      "value": 0.00100000,
      "n": 2,
      "scriptPubKey": {
        "asm": "OP_DUP OP_HASH160 230521033eaccad8b8d1acf0950db91e615fa554 OP_EQUALVERIFY OP_CHECKSIG",
        "hex": "76a914230521033eaccad8b8d1acf0950db91e615fa55488ac",
        "reqSigs": 1,
        "type": "pubkeyhash",
        "addresses": [
          "mii868jdhz5KcnQJLGam8X5d4iaxF6DHc9"   /* Exodus address */
        ]
      }
    }
  ],
  "hex": "0200000001d9e34e0c98fb58e4ef0171da6a52296a512056ceafdcda5cfe07a89ee8783950010000006a47304402203bb560f3991471a0f29a6b4c0cfe5528817f2446ded3917dff50297fad0b1a100220243ab5b627e1e805a5b4371a5d6f9e8b2be7a4f0fdc2250bc48711803a5133ed412102755b917aa8ceac36a9519b3f035820ef408211f624f04143f9f51e59f4959c9effffffff0300c2eb0b000000001976a9140bbd67acfcf027b602704351f85fb6cc21ea17d488ac805cd705000000001976a914af438d6f1ee03bd432f90fb8891a06d794f343a288aca0860100000000001976a914230521033eaccad8b8d1acf0950db91e615fa55488ac00000000"
}
```
Here we can check every output for each address (Alice, Bob, Exodus). Now Bob has to wait until confirmation of his transaction.


### 5) Checking fantasy token balance:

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
