Betelgeuse transactions are regular Bitcoin Gold transactions, which embed data in one way or another (Mainly using OP_RETURN).  Like any other Bitcoin Gold transaction, Betelgeuse transactions also need to pay fees to the miners. When is necessary have a destination address, Betelgeuse transactions have a very small output to "tag" the recipient of that transaction, which also needs to be accounted for.

The actual cost is based on the transaction fee and the minimum relay transaction fee settings, which can be configured with the `txconfirmtarget` or `paytxfee` and `minrelaytxfee` options.
