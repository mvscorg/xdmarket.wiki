
The goal of this page is to prevent you from having to read a dozen whitepapers on blockchains and token-based incentivization systems.

# Crypto Incentivization Backgrounder

## Preliminary stuff

### Byzantine Generals Problem

The Byzantine Generals problem: You are trying to do something that will only work if you coordinate nodes, and you have some unreliable communications, and some unreliable nodes.  How?

Solutions generally involve securing communications first and a system of voting second.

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

The first miner to solve the HashCash-like proof-of-work problem sends his solution to the whole network, along with a block.  The block is valid because it includes the solution to the proof-of-work (PoW) problem.  The winning miner is transferred new bitcoin, and can collect fees from folks who want their transactions prioritized. 

As soon as other nodes in the network verify that a valid block has been published to the network, they accept it.  Everyone else will, so there is no point in trying to fork - they will just end up on the short chain and everyone else operates on the longest chain, which is where the money is.

The network will derive a new HashCash-like PoW problem from that valid block, and all Miners will begin work on that problem, as their work on older problems will no longer be accepted by any nodes on the network.
 
Communications are "signed".  Users and nodes utilize unforgeable message signatures to prove that their communications are genuine.

Users create "wallets" that consist of a public and private key pair.  Owning the private key allows them to sign things that people can prove were signed by using their public key, which they publish so that people can do so.

Bitcoin is byzantine fault tolerant by nature of it's proof of work system and it's use of signed communications.

What you get is peer-peer network of miners that are incentivized to do the work required to process transactions and 

If you have more hash power than half the bitcoin network, you can basically take it over.  The network currently uses as much electricity as the country of Ireland does.

No one every has to solve the byzantine generals problem in this domain again: low-bandwidth communications that are worth spending money on and need to be verified true. 

### Ethereum

Ethereum builds on a network similar to bitcoins - PoW consensus blockchain.

It's transactions can contain bigger and more varied payloads than bitcoins.  An ethereum transaction can contain a limited computer program, like a loan calculator or a game.

When a miner accepts an Ethereum transaction:

If it's a request to transfer the native currency of the ethereum network (eth), they write that transaction, the rest of the network accepts it, and the eth has now changed hands.

If it's code: they accept any code that is being posted to the network, and write it to the blockchain, where it can be later addressed by future transactions.

If it's a request to run some code that's already on the blockchain, they accept that request, run the code with the inputs supplied in the transactions, and the code writes its results to the blockchain as an immutable record in perpetuity.

The [halting problem](http://www.cgl.uwaterloo.ca/csk/halt/) in CS says that you can't tell if code can stop.  That's a big deal.  So ethereum requires that each transaction pay for each instruction that is run by miners, and every bit that is written to the blockchain.  User are thereby disincentivized from writing a lot of crappy and malicious stuff.  If you don't include enough money to run what you asked to run, you just lose all the money you included and your shit gets rolled back.  Block mined.
 
Think about that.  You can write an app, post it to the network, and go get hit by a bus.  Your app will live on forever and scale to the transaction volume of the network, which is always increasing.  

Your app can't communicate outside of the blockchain, but it can talk to other apps on the blockchain, and you can always write an oracle to push data to the blockchain for it to read.

In V2, ethereum is changing it's consensus algo to proof of stake.  This will greatly reduce the costs to run the network in terms of electricity.  There is a lot to proof of stake and I barely grok it, nevermind all the incentives and exploits involved, yet.

You can build any data structure in your ethereum app, operate on it, like an app that uses TOKENS!
  
### Dash

The mining is still PoW, but I think it's the third most important evolution in blockchain implementationss because they have a DAO-like governance system built in.  The network includes a way to vote on stuff like upgrades and network changes, and it works.  

They also have a two-tiered network.  Miners can upgrade to "Masternodes" by offering more services to the network and meeting reliability and hash power requirements.  They get paid more as well.  They call it Proof of Service.  and example would be Oracle services.  The network can agree on more services and payments for masternodes.  Kind of like a government utility, right?  Cool.

They do some mixing for privacy and stuff but the two-tier mining services and DAO-like governance are the big innovations.  It seems to be working fairly well so far.

## Token-based systems

### Steem

Steem is a medium.com clone. Using Steems bespoke blockchain based currencies, Steem incentivizes people to write stories and rate stories in a way that the community appreciates.

Steem is not built on any other blockchain.  They implemented their own blockchain, have their own networks of miners, oracles, and other stuff.  They have a hybrid of Proof of Work and reputation-based voting to create new blocks - some nodes are miners, some are "witnesses".

I think it's way more complex than would be required if implemented on the ethereum network a couple years from now, but that wasn't an option when it was released.  It was really an incentivization tour-de-force when it was released.

The way it works is that the network creates a few tokens (currencies) when new blocks are mined - Steem (STEEM),  Steem Power (SP), and Steem Dollars.

You get awarded STEEM when people vote up your blog post.  They actually reward a half-dozen different activities that are positive for the content and quality of the net and are measurable - I just don't have time to tease them back out of the whitepaper and list them here.  You can WORK-IN (earn by working) this way.  10% of the market cap of STEEM each year gets distributed to users who write stuff that the Steem community digs. 

There are a wide variety of tactics employed to avoid gaming voting.  You'll see that throughout the whitepaper - the network utilizes many mechanisms to avoid gaming each gamable activity.  Too many to cover here.

The STEEM token is highly inflationary.  You don't want to hold it.  You can convert it to SP, or sell it for SMD.

SP is used to vote up and vote down stories and is non-transferrable.  It's a "power"-type token.  It's used for modifying the platform.  STEEM is easy to convert to SP - instant.  SP can be converted to STEEM only over two years in 104 equal payments.  And, if you just sit on SP, you will accrue STEEM, as interest.  So they want you to be a long-term holder and user of SP.  They incentivize involvement.  

STEEM is a intermediate token that is used to implement characteristics of the other two tokens.  Smart, huh?

SMD is a stable-token that is tradable for a dollars worth of STEEM.  You can BUY IN by buying SMD.

Liquidity providers are part of the steem network and always keep that one dollars worth of STEEM offer open.  You hold SMD, it's like holding USD, but SMD also accrues interest.  This is set by the network to encourage holding when needed.  But if SMD is trading above a dollar, interest is cut off.  

The steem network retains a pool of oracles that compare the price of SMD and STEEM and USD on markets outside the network and report this info back to the liquidity providers - a reputation-based network that is rewarded for accuracy - anti-collusion is achieved by delaying action based on this oracle network and using moving averages.

For every SMD the network creates, it creates $19 worth of STEEM.  The network distributes these to incentivize creation of great subjective content, and maintenance of their stablecoin.

It's actually more complicated than that!  I don't understand the governance mechanism  - AFAICT, governance is done primarily by dictate of the original owners of the network.  They really are central-bankish in that way.

### Maker

Don't have time for this.

# Incentivization in Design

## A simple example

I'll present this via spreadsheet.