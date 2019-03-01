### 1) Installation

You will need appropriate libraries to run Betelgeuse on Unix, please see [doc/build-unix.md](../tree/master/doc/build-unix.md).
You will need to install git & pkg-config:

sudo apt-get install git 

sudo apt-get install pkg-config

Clone the Betelgeuse repository:

git clone https://github.com/santos177/OmniG/.git
cd omnicore/
Then, run:

./autogen.sh
./configure
make


### 2) Configuration

Betelgeuse utilizes the same configuration setup as Bitcoin Gold Core:
The default configuration directory defaults to ~/.bitcoingold/ directory.
The default configuration file defaults to bitcoingold.conf .
It's important to utilize the txindex=1 and server=1 options and also the datacarriersize=220 for the OP_RETURN data that we need to send.

A sample config shown below:


```
rpcthreads=64 #adjust based on your system resources/need
server=1
txindex=1
rpcuser=<unique username>
rpcpassword=<unique password>
rpcallowip=127.0.0.1
datacarriersize=220 #this is very important!
testnet=1  #if you want to play in testnet
```


### 3) Initial Launch

Start Betelgeuse using ./bgoldd. The inital parse step for a first time run will take up to one hour or more, during this time your client will scan the blockchain for Betelgeuse transactions. You can view the output of the parsing at any time by viewing the log located in your datadir, by default: ~/.bitcoingold/omnicore.log.

If a message is returned asking you to reindex, pass the -reindex flag as startup option. The reindexing process can take serveral hours.

After this step completes, check that the installation went smoothly by issuing the following command ./bgold-cli omni_getinfo which should return the Betelgeuse as well as some additional information related to the client.


### 4) Current feature set:

-Broadcasting of simple send (tx 0) , and send to owners (tx 3)

-Obtaining all balances (including smart property) for an address

-Obtaining all balances associated with a specific smart property

-Retrieving information about any Betelgeuse transaction

-Retreiving detailed information about a smart property

-Retreiving active and expired crowdsale information

-Creating and broadcasting transactions based on raw Betelgeuse transactions with omni_sendrawtx

-Creating any supported transaction type via RPC interface

-Meta-DEx integration

-DEx integration

-Support for class B (multisig) and class C (op-return) encoded transactions

-Support of unconfirmed transactions

-Creation of raw transactions with non-wallet inputs
