When we want to send some tokens to other person, we need 3 things:

1) We need the client synchronized.
2) Have tokens in balance
3) Have some BTG

In this example we are going to send 1 token  from address "n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9" (our address) to   "mmyWM7ayXngP2xGKd7ei6U4RaVwSQwC9GY" (receiver's address).



### 1) Synch

To see if we are synchronized, just use the command:

```
./bgold-cli omni_getinfo
```
the output is going to be:

```
"omnicoreversion_int": 1,
"omnicoreversion": "",
"mastercoreversion": "",
"bitcoincoreversion": "",
"block": 40910,
"blocktime": 1550773829,
"blocktransactions": 0,
"totaltrades": 0,
"totaltransactions": 3,
"alerts": [
]
```
In this case we are using the BTG testnet. You can see here the "block" information. If you have some doubts about it, you can compare this with the BTG testnet explorer: https://test-explorer.bitcoingold.org/insight/


### 2) Balance available

If our address is "n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9" and we need to send tokens of the id = 3, we need to see if there's balance available using the command:
```
./bgold-cli omni_getbalance "n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9" 3

```
the output for this example is:
```
{
  "balance": "99999",
  "reserved": "0"
}

```
this means we have 99 999 tokens availables.


### 3) BTG available

This is a very important point. We always need a little bit of BTGs in our address to make omni transactions. See this listing the unspent outputs for n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9 .

```
bgold-cli "listunspent" 0 999999 '["n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9"]'
```
```
[
  {
    "txid": "dc905f17b42a258e7de9df41b88afaba6bf61aa364f73d9dde6d2539b5f565b9",
    "vout": 0,
    "address": "n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9",
    "account": "",
    "scriptPubKey": "76a914f45798128869af153016cb8a11aa495d9bfbf08c88ac",
    "amount": 0.99980500,
    "confirmations": 6,
    "spendable": true,
    "solvable": true,
    "safe": true
  }
]

```
this means we have 0.99980500 BTG to use. On this transaction (in testnet) we are going to spent 0.0000514 BTG approximately.


### 4) Sending Tokens

 To send 1 token from our address to another. We use the omni_send command:

```
./btg-cli omni_send "n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9" "mmyWM7ayXngP2xGKd7ei6U4RaVwSQwC9GY" 1
```
the output is:

```
8da0c9fbd9ca2c46c171bae7e2fcd0f1f1e616e80336f9a2f9b1c06c4e68dc29
```
The transaction in the BTG testnet explorer:
https://test-explorer.bitcoingold.org/insight/tx/8da0c9fbd9ca2c46c171bae7e2fcd0f1f1e616e80336f9a2f9b1c06c4e68dc29


### 5) Checking token balance in receiver's address.

Using omni_getbalance again with the receiver's address and the propertyId equal to 3.

```
./bgold-cli omni_getbalance "mmyWM7ayXngP2xGKd7ei6U4RaVwSQwC9GY" 3
```
the output:

```
{
  "balance": "1",
  "reserved": "0"

```


### 6) Checking token balance in our address.

It contains 99998 tokens now:

```
./bgold-cli omni_getbalance "n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9" 3
```
the output is:

```
{
  "balance": "999998,
  "reserved": "0"
}


```
