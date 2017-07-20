
The goal of this page is to prevent you from having to read a dozen whitepapers on blockchains and token-based incentivization systems.

# Crypto Incentivization Backgrounder

## Preliminary stuff

### HashCash

HashCash is a proof-of-work (PoW) system that was designed to eliminate spam.

In the HashCash system, senders of email were required to perform a very difficult calculation via brute force.  This requires a significant investment.

Receivers of email were required to verify that the calculation was performed by the sender.  Verifying is trivial and requires no investment.

This raised the cost of mass-spamming users of HashCash, without imposing a significant cost on legitimate users, who don't send mass amounts of email.

## Blockchains

### Bitcoin

Bitcoin is an implementation of a network that participates in a decentralized, consensus-driven database (also called a "ledger").

The bitcoin database is used to track transfers of the currency "bitcoin", as well as to propogate other data.  All transfers and other data are posted to the network in what are called "transactions"

Users use nodes to send transactions to the network.

The bitcoin database or ledger or blockchain is organized as a chain of "blocks".  Each block contains all transactions since the last block was accepted by network consensus.  Each block also contains a hash of the header of the last block and all the transactions included in this block.

Miners are special nodes that race one another to solve a HashCash-like computation problem.

The first miner to solve the HashCash-like proof-of-work problem sends his solution to the whole network, along with a block.  The block is valid because it includes the solution to the proof-of-work (PoW) problem.

As soon as other nodes in the network verify that a valid block has been published to the network, they accept it.  

The network will derive a new HashCash-like PoW problem from that valid block, and all Miners will begin work on that problem, as their work on older problems will no longer be accepted by any nodes on the network.
 
Communications are "signed".  Users and nodes utilize unforgeable message signatures to prove that their communications are genuine.

Users create "wallets" that consist of a public and private key pair.  Owning the private key allows them to sign things that people can prove were signed by using their public key, which they publish so that people can do so.

Bitcoin is byzantine fault tolerant by nature of it's proof of work system and it's use of signed communications.

To be continued.  Grabbing food.

### Ethereum

### Dash

## Token-based systems

### Steem

### Maker

# Incentivization in Design

## A simple example
