Crowdsale is a very common way to finance Startups or small business. Selling tokens as part of the company or maybe as a promise of futures benefits, can be used to grow up a lot of interest projects or ideas around the world.

On this example Alice is going to create a crowdsale for his Startup called CryptoPower, then some inverstor (Bob) is going to purchase just 1 cryptopower token using fantasy coins (on this example those coins have propertyId equal to 3). Finally alice close the crowdsale manually.
Important: We need BTG in the Alice address, and Bob address to make the transactions, as always.


### 1) Checking balance on fantasy token:

Every crowdsale, exchange his tokens for others on top of the protocol. On this case CryptoPower exchange cryptopower tokens for fantasy tokens. Fantasy tokens are the number 3 on the list of properties, we can check this  using the command:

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
Now Bob needs to check his balance for fantasy tokens using omni_getbalance command, Bob's address is mqckAabDLxFku2QJM6cSw2F78v2rL25qZA:

```
bgold-cli omni_getbalance "mqckAabDLxFku2QJM6cSw2F78v2rL25qZA" 3
```
the output is:

```
{
  "balance": "1000",
  "reserved": "0"
}

```
Bob have 1000 fantasy tokens.


### 2) Creating Crowdsale

The Alice's address is mkDnwgHMnsgj14Zmm8eyywvZPprF5FtWvR, now we have to use the next command to create the crowdsale:

```
bgold-cli omni_sendissuancecrowdsale "mkDnwgHMnsgj14Zmm8eyywvZPprF5FtWvR" 1 2 0 "crowdsale" "crowdsale" "CryptoPower" "www.cryptopower.com"  "solar power driven by crypto" 3 1 9999999999 0 50
```
The first argument is Alice's address. The second one is the ecosystem (1: main ecosystem). The third is divisible or indivisible tokens option (2: divisible), next, number zero means we don't have previous crowdsales. The others args are name, category, subcategory, web site, data, property desired (this is 3 because Alice want to exchange cryptopower tokens for fantasy tokens), tokens per unit (on this case is 1:1), the deadline of the crowdsale as Unix timestamp , early bird bonus for participants in percent per week (on this case is 0 to simplyfing) , a percentage of tokens that will be granted to the issuer (for Alice 50% of each emmited token).

After the confirmation of the block, we can watch the existance of the crowdsale using the command:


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
    "name": "CryptoPower",
    "category": "crowdsale",
    "subcategory": "crowdsale",
    "data": "solar power driven by crypto",
    "url": "www.cryptopower.com",
    "divisible": true
  }
]
```
Alice's crowdsale is ready to receive investors and his property id is 4.


### 3) Investing in the Crowdsale

Bob can now invest on the crowdsale, just sending fantasy tokens to the Alice's Address:
On this case, is going to send just 1 token.
```
./bgold-cli omni_send "mqckAabDLxFku2QJM6cSw2F78v2rL25qZA" "mkDnwgHMnsgj14Zmm8eyywvZPprF5FtWvR" 3 1
```
After the confirmation of the block, Bob can see his crytopower token (property id equal 4) on this balance:

```
./bgold-cli omni_getbalance "mqckAabDLxFku2QJM6cSw2F78v2rL25qZA" 4
```
the output is:

```
{
  "balance": "1",
  "reserved": "0"
}
```
Checking the Bob's balance for fantasy tokens:

```
./bgold-cli omni_getbalance "mqckAabDLxFku2QJM6cSw2F78v2rL25qZA" 3
```
the output is:

```
{
  "balance": "999",
  "reserved": "0"
}
```

### 4) Closing the Crowdsale manually

Alice can close the crowdsale at anytime, just using the command:

```
./btg-cli omni_sendclosecrowdsale "mkDnwgHMnsgj14Zmm8eyywvZPprF5FtWvR" 4
```
After the block confirmation we can see the status of the crowdsale using the command:

```
./btg-cli omni_getcrowdsale 4
```
the output is:

```
{
  "propertyid": 4,
  "name": "CryptoPower",
  "active": false,
  "issuer": "mkDnwgHMnsgj14Zmm8eyywvZPprF5FtWvR",
  "propertyiddesired": 3,
  "tokensperunit": "1.00000000",
  "earlybonus": 0,
  "percenttoissuer": 50,
  "starttime": 1550962429,
  "deadline": 9999999999,
  "amountraised": "1.00000000",
  "tokensissued": "1.50000000",
  "addedissuertokens": "0.00000000",
  "closedearly": true,
  "maxtokens": false,
  "endedtime": 1550962450,
  "closetx": "7cfb96776fa4879082b221113b6f61ae8ddba66a99a3ff46b4b42dd87359a05b"
}

```
data "closedearly" is true, which means Alice closed the crowdsale before the deadline.

See more information here: https://github.com/OmniLayer/spec#new-property-creation-via-crowdsale-with-variable-number-of-tokens

Watch the Tutorial: https://youtu.be/WD7KgR5yZAA
