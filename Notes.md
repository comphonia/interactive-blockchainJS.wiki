# Implementing Blockchain using JavaScript
## What is blockchain?
Blockchain technology is the new buzzword in the business world, it is often associated with Bitcoin, decentralized cryptocurrency created using blockchain technology.
## How does blockchain work?
A blockchain network is comprised of nodes, they all listen for transactions in the network, each node has a copy of the ledger (a register of chronological events that happened on the network), these events are broken down into blocks that contain a group of transactions. These blocks are linked in a way that one references the next.
Who are the participants of a blockchain?
Nodes or computers, each node’s activity is controlled by a software and a protocol dictated by the software. This eliminates the need for a centralized institute such as a bank. 

## Securing blockchain
Before a block is added to the chain, it must be valid, true and relevant
### Validity
Check if the user has the money to spend
Prevent a double spend (utilizing the same currency before the initial transaction is completed)
Disregard invalid transactions
### Truthfulness
Ensure truthfulness of a transaction with cryptographic signatures
### Relevancy
Prevent DDOS attacks on the network, implementing a mechanism for charging per transaction. A fee in addition to proof of work and proof of stake can reduce spamming.


## Crypto Economics
The use of incentives and cryptography to design new kinds of systems or networks. 
Merkle trees

## Proof of work
Proof is an economic measure that prevents DDOS attacks and service abuses by requiring value from the miner. The work will be solving a cryptographic function (CPU cost function). The miner will have to utilize massive CPU/GPU cycles to find a nonce (repeatedly hashing a block and checking if the resulting value has a required number of zeros, determined by the difficulty level.)
The proof is easy for verification but hard to generate. 
Incentives are built into a system to reward miners who submit new blocks. The reward is the currency being mined, this currency also increases the supply to the network

## Misc
Data in blockchain is called a ledger or register.
Bitcoins nonce is about 200 quintillion 

## References
[https://www.btcwires.com/round-the-block/how-long-does-it-to-mine-1-bitcoin-btc/](https://www.btcwires.com/round-the-block/how-long-does-it-to-mine-1-bitcoin-btc/)
[https://www.packtpub.com/application-development/learn-javascript-build-your-own-blockchain-video](https://www.packtpub.com/application-development/learn-javascript-build-your-own-blockchain-video)
[https://en.bitcoin.it/wiki/Mining](https://en.bitcoin.it/wiki/Mining)
[https://www.amazon.com/dp/B0785WDHS3 (Highly recommended)](https://www.amazon.com/dp/B0785WDHS3 (Highly recommended))



