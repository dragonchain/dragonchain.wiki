
#### Where is blockchain technology needed?

Blockchain technology is not necessarily "required" now, but rather may play an important role in securing the strategic data and activity of an organization. Anywhere that operations are currently undertaken with complex orchestration and between multiple groups could benefit.   Anywhere that operations may not currently be automated due to human factors including internal politics and indecision may benefit.   

Given the current trend in the financial sector, Blockchain technology will be one of the primary methods for verifying transactions. The ability to provide a common platform for transaction processing, tied with high security standards and an immutable state ledger with extremely high levels of non-repudiation allows application in ways that we cannot currently imagine.

#### What is the difference between dragonchain or a sidechain in terms of interoperability?

Dragonchain is a platform, and can act as a sidechain with many many interop methods...For example, the system can checkpoint into Bitcoin (or one or more other blockchains), it can also allow you to wrap transactions or blocks into dragonchain transactions (experimental). Standards could also be developed for such wrapping. With the checkpoint, we will provide a way to calculate risk of counterfeit and extrapolate that risk to a dollar value. 

Bitcoin (or other) public addresses can also be used as a way to interoperate with other systems and parallelize tokens between the public and private networks.

##### Thoughts on Blockchain standardization?

Components that I've proposed via W3C for standardization (not necessarily up to date) - [Blockchain Standardization Notes](https://docs.google.com/document/d/1xtfK1C7JbOLx-YztqEDloKBRXWwtFBaLm9pcSwLygAg/edit#heading=h.ie9haz2a79hp)

#### Why is Dragonchain needed, or why aren't Bitcoin and Ethereum good enough?

We would _never_ say that Bitcoin (especially Bitcoin) or Ethereum are "not good enough" - in fact, our architecture specifically calls to leverage the massive and unprecedented value of public blockchains (especially Bitcoin with its hash power). This may be hard to quickly explain on Slack, but we want to make integration of legacy and new systems with blockchain much easier and less risky than it currently is.

As an example, currently, if you want to build a blockchain backed system with Bitcoin, you will need to both (1) create a wholly complete internal and centralized system to maintain your customer/private data and (2) have enough knowledge of Bitcoin to integrate that system with Bitcoin tokenization or other PoE capabilities.

With Ethereum, you will also need advanced Ethereum knowledge, and though you can now use more capable smart contracts than are available in the Bitcoin ecosystem, you will have to take some risk in the unknown unknowns with the network, as well as the known risks of community forking.

At the same time, an entirely private blockchain or permissioned ledger has many weaknesses.

We consider the Dragonchain architecture to offer a spectrum of risk from simple and total internal trust, up through various verification contexts, and all the way to a public bridge to a proof of existence/checkpoint into Bitcoin (or other) public blockchain.

We're attempting to mix a "tried and true" classical software architecture (security and scalability) with a decentralized blockchain system, with simplified integration for those without blockchain experience, whilst allowing an organization to retain complete and explicit control over its data, processing, and network without worry about the community or public network.

#### Can you provide specific use cases that you are targeting?  

We've focused on several areas.

[W3C Use Case Documentation](https://docs.google.com/document/d/1JiGV7IUt1PTZg3JvBp9Cr0V7RyosOB_w-z6mMh87ktk/edit)

[[images/diagramfromFAQmod.png]]

## Payments Platform

Working with the payments team to provide necessary features as defined in the Adaptive Payments Platform.    
 - Increased security    
 - Traceability     
 - Tokenization and Permissions      
 - Audit capabilities      
 - Fraud assessment     
 - Flexibility to add new payment processors      
 - Flexibility to adapt to new compliance or processing changes       
 - Reduction of international transfer costs     
 - Lower transaction and conversion fees       
 - No down time in complex environments      

## Audit Service

 - Provide a direct and simple method for the posting of arbitrary payloads for later audit or state inspection.      
 - Provides non-repudiation of events/transactions (non-tamper proof - information assurance).

## DRM
Use of blockchain within many groups within the organization to provide proof of ownership and digital chain of custody over assets.      
 - Provide proof of ownership in a novel and more fair manner to users/customers      
 - Common rights repository (potentially backed with smart contracts to simplify and codify complex legal arrangements)      
 - Provide a digital certificate of authenticity    

## Legal - Electronic Discovery    

Blockchain can provide a simple way to segregate clearly non-relevant documents, transactions, and communications as defined by continually amended Federal Rules of Civil Procedures and similar procedures. It will also provide proof of an immutable record of relevant transactions or system state.    

## Internal Facing Currencies

A blockchain platform will enable the creation of individual custom currencies which can provide a medium of exchange and the ability to model internal economies. With such a model and medium of exchange, a group can quantify, monetize, and incentivize valuable behavior.     
### Examples
 - Internal prediction market - provide more accurate and timely communication up the ranks about key project success and failure     
 - DevCoin - Dev Central managed currency awarded for activities related to valuable contributions to projects, including committed code, documentation, technical talks, etc. This currency may develop value in bragging rights or badging, as well as in payment for code review from approved reviewers (increasing the value of effective technical review). It may also be used to track and incentivize any point in the development and approval process.        
 - Systems engineering groups (e.g. sysadmins, release management) - groups such as this operate as de facto political economies (i.e. favor or power based politics). Quantifying activity in such a group will allow transparent and metrics based management, as well as allow the development of incentive based operations with their internal customers.
Healthy rewards incentives

### What is the industry adoption rate of this technology?    

Adoption is rapidly increasing. In a recent report http://www2.deloitte.com/uk/en/pages/innovation/articles/blockchain.html, Deloitte anticipates a number of applications for blockchain technology across various industries.   They illustrate use cases in banking, finance, entertainment and content producers, and public sector among others.   More advanced implementations are currently underway, being put in place by organizations such as Nasdaq, Intel, Microsoft, for a variety of applications.   The most advanced financial and security spaces are either already offering, building, or researching blockchain technology for its strategic application of new capabilities or automation.   Use cases currently run the gamut, attempting disruption in areas such as secure and anonymous cloud storage, diamond and wine asset tracking and certification, IoT platforms, online password repositories, and more.     

[[images/bitcoinnetwork.png]]    
We are still in the early phases of this technology, but it is progressing at a much faster pace than technologies in the recent past.    

### What is the maturity of tooling and standards around this technology?     
Currently, the level of standardization of blockchain implementation itself is relatively low. However, the standards at use within blockchain implementations is high due to the standards set by Bitcoin.   That is, for trust-less blockchain implementations (i.e. public currency implementations), there are only 2 known/published algorithms for mining, that of Proof of Work (PoW), and Proof of Stake (PoS).   Also, nearly every blockchain and cryptocurrency implementation uses the same cryptographic algorithms for hashing and signing as that of the Bitcoin implementation (that of SHA-256 and ECDSA/secp256k1.   It is also important to note that application of these algorithms is very consistent and uniform nearly across the board.   Currently, the only outliers on the base blockchain algorithm functional implementation are special use cryptocurrencies that for example seek anonymous payments or special handling to ensure deterministic smart contract execution.     

### Why would someone use blockchain over other solutions?      
Use of a common platform, defined and protected by Enterprise wide agreement (interface, cryptographic algorithms, data storage, validation logic) would greatly help the organization to become more agile in implementation of business features. Institution of the capabilities of internal and custom currencies could vault the organization's strategic technology capabilities ahead radically and provide value far ahead of our competitors.    

## Edge Data
The ability to "push data to the edge" will allow individual systems to gain great value in distributed computing without separate and redundant implementation. Most systems and services need to gather data from disparate systems in order to answer a request from a customer or guest.   A system such as this using current applied technology will necessarily need to do one of the following:    
 - Reach out live to each other system to get that data (and hope that the other systems are operational)    
 - Implement local caching, including the complexity of cache updates for each other system, taking into account data cycle and staleness profiles.    

[[images/access2remotedata.png]]    
Access to Remote Data - Current State     

With a blockchain platform, a system may instead "subscribe" to a feed of information that is important to its operations.This subscription capability and credential requirements will be controlled by the data producer/owner.   The subscribing system may subscribe based upon verification criteria (e.g. "immediate" or "post Phase 3 verification").   Custom caching implementations are not necessary, as the latest approved state is available locally.   That is, the entire Enterprise could be disconnected or even down, and a service can still operate (with the ability to issue warning after a period of time, or even stop operation at will -- all based upon pre-defined business rules).     

[[images/access2datalocalaccess.png]]
Private Blockchain Access to Data (Local Access)    

Blockchain is a groundbreaking technology that has proven radical value in real applications in industry over a relatively short time. In the over 25 years of my software technology career, I've seen no other technology platform approach such power and promise as blockchain and cryptocurrency other than the Internet itself. The combination of decentralized secure and provable state along with system currency features provides unique capabilities that when considered holistically, stand alone among competing technology. That is, it is wrong to consider blockchain vs. database or blockchain vs. caching. One needs to consider the full capability of the platform and how dissimilar applications and services may use a subset of the common platform capabilities to their benefit and interoperate in ways not possible today.