
![draft](img/draft.png)

## Transaction Types:

### Deposit:

When user transfers PSC on Ethereum to the Plasma contract. A new transaction in generated on the Parsec chain to give funds to the user. Duration is about 30 secs on Ethereum + 1-5 secs on Parsec chain.

```
From: /  
To: address of sender/receiver (same person)  
Value: amount of PSC transferred  
Gas: 0  
GasPrice: 0.00000x PSC  
Fee: 0  
Time: can be deducted from header of block where tx included or from time of event on main net.  
States: pending A (Ethereum ~30 sec), pending B (Parsec 1-5 sec), complete  
```

### Transfer:

Transfer from one user to another on the Parsec Chain. A fee needs to be payed. Duration is about 1-5 secs.

```
From: address of sender  
To: address of receiver  
Value: amount of PSC transferred  
Gas: 20,000  
GasPrice: 0.00000x PSC  
Fee: calculated from gas * gasPrice  
States: pending (1-5 sec), complete  
```

### Burn Exit:

To do a fast exit, the user has to burn some coins on the Parsec chain. for this he/she sends a transaction to 0x00 or bridge address (1-5 secs). once this is mined, the user has to wait until the header of the block is inserted in the Ethereum chain, this process is called finalization (~2 min). Once the burn is finalized, the user can send an Etheureum transaction to claim his funds (~30 sec).

```
From: address of sender  
To: address of bridge contract  
Value: amount of PSC to exit  
Gas: 20,000  
GasPrice: 0.00000x PSC  
Fee: calculated from gas * gasPrice  
Time: can be deducted from header of block where tx included  
States: pending A (Parsec 1-5 sec), finalizing (Ethereum ~30 sec), available, pending B (Ethereum ~30 sec), complete  
```

### Halting Exit:

When user tries to withdraw PSC from Parsec chain to Ethereum network. An exit is initiated on the Ethereum chain (duration ~30 sec). From this point on The user has to wait 7 days for his exit to be challenged. After 7 days, if not challenged, the user can claim his withdrawal (~30 seconds).

`No transaction data on Parsec chain needed`
```
States: pending A (Ethereum ~30 sec), in queue (7 days), challenged/pending B (Ethereum ~30 sec), complete
```

### Computation:

This is a transaction that calls a smart contract with some data.

```
From: address of sender  
To: address of smart contract  
Value: amount of PSC to send to contract  
Gas: x00,000  
GasPrice: 0.00000x PSC  
Fee: calculated from gas * gasPrice  
Time: can be deducted from header of block where tx included  
States: pending (1-5 sec), complete (computation can be success or failed)  
```

![mock](img/mock.png)