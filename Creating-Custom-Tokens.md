One of the principal features that Betelgeuse brings to Bitcoin Gold blockchain are the tokens. Tokens can represent economic instruments like stocks, options, bonds or maybe concert tickets,  almost every asset that you can imagine in the real or virtual world (do you know cryptokitties?). Tokens can be emitted by an issuer, the only responsible for the amounts created. Also can be sended, even traded. In this example we only going to create a new token.

On this example we are going to create tickets for Daft Punk Concert and send it to a custumer, the show manager's  is going to create 100000 tickets using the address: "n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9", and then sent 1 of those to the customer's  address: "mmX6Rkdv1q274deRo1KCHiLztScHom4LKA" , with a transaction fee of 0.0006 BTG.

### 1) List unspent outputs

Firt of all, we need BTGs in the issuer's address.

List unspent outputs for n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9 .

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
  },
  {
    "txid": "06ceea989047a2f62352908134139e8bdf753eed5b31fe9356fc564ae8bfccc0",
    "vout": 0,
    "address": "n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9",
    "account": "",
    "scriptPubKey": "76a914f45798128869af153016cb8a11aa495d9bfbf08c88ac",
    "amount": 0.10000000,
    "confirmations": 9,
    "spendable": true,
    "solvable": true,
    "safe": true
  }
]


```

### 2) Creating Tokens (with an amount fixed)

Create the tickets using command omni_sendissuancefixed, adding the ecosystem (main=1, test=2), saying it is a indivisible token (indivisible=1, divisible=2),the previous id equal 0 (zero for new tokens), category (Event), subcategory (Concert), the name of the concert, url, data, and amount of tickets to create. 

```
./bgold-cli omni_sendissuancefixed "n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9" 1 1 0 "Event" "Concert" "Daft Punk 2019 Munich" "www.daftpunk.com" "first Show using BTG for payment and tickets" 100000

```
The output is:
```
5db53712c2f7b6f07fb244bfbdfaa19dd99b81a8375f64c6c864c10c9a63c853
```
### 3) Checking the Omni transaction details:

Using the tx id is possible have more details about the transaction:

```
bgold-cli omni_gettransaction "5db53712c2f7b6f07fb244bfbdfaa19dd99b81a8375f64c6c864c10c9a63c853"
```
the output is:
```
{
  "txid": "5db53712c2f7b6f07fb244bfbdfaa19dd99b81a8375f64c6c864c10c9a63c853",
  "fee": "0.00006500",
  "sendingaddress": "n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9",
  "ismine": true,
  "version": 0,
  "type_int": 50,
  "type": "Create Property - Fixed",
  "ecosystem": "main",
  "propertytype": "indivisible",
  "category": "Event",
  "subcategory": "Concert",
  "propertyname": "Daft Punk 2019 Munich",
  "data": "first Show using BTG for payment and tickets",
  "url": "www.daftpunk.com",
  "amount": "100000",
  "confirmations": 0
}

```
The transaction in the BTG testnet explorer:
https://test-explorer.bitcoingold.org/insight/tx/5db53712c2f7b6f07fb244bfbdfaa19dd99b81a8375f64c6c864c10c9a63c853

### 4) Checking the list of properties

After confirmation of the transaction we can look for our property (with id=3):

```
./bgold-cli "omni_listproperties"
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
    "name": "Daft Punk 2019 Munich",
    "category": "Event",
    "subcategory": "Concert",
    "data": "first Show using BTG for payment and tickets",
    "url": "www.daftpunk.com",
    "divisible": false
  }
]
```

### 5) Checking token balance in issuer's address.

After check the creation of the new property, we can see in the issuer's address 100000 tickets:

```
./bgold-cli omni_getbalance "n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9" 3
```
the output is:

```
{
  "balance": "100000",
  "reserved": "0"
}

```


### 5) Send the tokens from issuer to customer

Using the omni_send command we send from the issuer to customer just 1 ticket.

```
./btg-cli omni_send "n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9" "mmX6Rkdv1q274deRo1KCHiLztScHom4LKA" 1
```
the output is:

```
44d4812e5b166a593d49084757b137c97c79f6904bb6ff28378d05bf500ecacd
```
The transaction in the BTG testnet explorer:
https://test-explorer.bitcoingold.org/insight/tx/44d4812e5b166a593d49084757b137c97c79f6904bb6ff28378d05bf500ecacd

### 6) Checking token balance in costumer's address.

Using omni_getbalance again with the costumer's address and the propertyId for our tickets

```
./bgold-cli omni_getbalance "mmX6Rkdv1q274deRo1KCHiLztScHom4LKA" 3
```
the output:

```
{
  "balance": "1",
  "reserved": "0"

```

### 6) Checking token balance in issuer's address.

It contains 99999 tokens now:

```
./bgold-cli omni_getbalance "n3nv6zzjoxebAdeXBuWBYGoCYKXyySg3d9" 3
```
the output is:

```
{
  "balance": "99999",
  "reserved": "0"
}


```

Watch the Tutorial: https://youtu.be/hWJpSw4jgGE
