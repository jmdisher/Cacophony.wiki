Decentralization is often either vaguely, incorrectly, or not at all defined.  This leads to some confusing communication about the topic.  As a result, this page serves as an attempt to define various system design strategies (some more decentralized than others) in order to provide a richer context for the discussion.

The types of systems we will define:

* Centralized client-server systems
* Federated systems
* Blockchain-based systems
* Peer-to-peer systems

Some related ideas will also be discussed:

* Decentralized versus distributed
* "Decentral-washing"

Before we get started, another term used in this document is **source of truth**:  This is the data that an application actually relies on reading and updating as part of its normal operation.  This is as opposed to a **cache** (which is a partial subset of the source of truth used for optimization) or a **projection** (which is a read-only interpretation of the source of truth to speed up or simplify its interpretation).


# Centralized client-server systems

All the data and user management is controlled and owned by a single central authority.

[![Client-server System](img/client-server.jpeg)](svg/client-server.svg)

**Examples**:

* Most websites operating today

**Source of truth**:  Single-owner data centre.

**Censorship concerns**:  Highly censored by both the central authority as well as political authorities in both server and client geographies.

**Pros**:

* Simple to design and can be changed at any point (although this may disrupt clients)
* Easily monetized by the central authority as they have control over the users and, typically, ownership of their data or means of productivity
* Performance is usually good as the central authority controls the entire system and is only bound by what can be done in a data centre and what bandwidth latency characteristics define the network between the server and client devices

**Cons**:

* Quite expensive to operate (not feasible for most non-commercial use-cases)
* Changes to offering/pricing can make this a risk to the clients (lock-in)
* The client has no control over security of their data or user credentials
* Any problem in the system typically brings down or disrupts the system for all users


# Federated Systems

These systems typically operate much like client-server systems, except that there isn't a single authority, but many.  These servers communicate via the protocol which defines the federation but are otherwise independent.

[![Federated System](img/federated-servers.jpeg)](svg/federated-servers.svg)

**Examples**:

* E-Mail
* Jabber
* (some single sign-on systems are arguably federated parts of centralized systems)

**Source of truth**:  Sharded across federation (minimal/no overlap/redundancy).

**Censorship concerns**:  Each server could be censored by both the central authority as well as political authorities in their geographies, but none apply to the entire network.

**Pros**:

* Typically fairly cheap to operate (highly feasible for home users and non-commercial interests)
* A single failing server has no impact on the other users
* Individual clients aren't locked-in to a single server or service provider

**Cons**:

* More complicated to design
* Typically very rigid in what they are meant to accomplish
* At risk of "embrace, extend, extinguish" by large players entering the federation


# Blockchain-based Systems

These systems may present themselves to users as traditional client-server systems but, if they are made correctly, are not associated with any particular server instance and any user could theoretically interact with the application, themselves.

[![Blockchain-based System](img/blockchain-mediated.jpeg)](svg/blockchain-mediated.svg)

**Examples**:

* BitCoin
* Ethereum (or other)-based DAO (Decentralized Autonomous Organizations)

**Source of truth**:  The blockchain.

**Censorship concerns**:  Censoring data on a public blockchain is generally considered impossible.

**Pros**:

* There is no single server to fail, so long as the network is stable
* All clients maintain complete control of their identity and on-chain assets (if made correctly)
* Monetization by the original creator, and sometimes even users, is theoretically possible
* In many cases, the system cannot be changed so clients can depend on it operating forever

**Cons**:

* Incredibly expensive to operate (in some cases, rivaling the value of some nations' GDP)
* Unsolvable scaling difficulties shared by all users
* Generally completely inflexible, once deployed
* Very narrow use-cases


# Peer-to-peer Systems

These are systems which have no notion of the distinction between _server_ and _client_, treating them both as merely _nodes_ on the network.  While the bootstrapping of these networks typically has a quasi-centralized shape, there is nothing special about the _bootstrap nodes_ other than they are likely to be online.

[![Peer-to-peer System](img/peer-to-peer.jpeg)](svg/peer-to-peer.svg)

**Examples**:

* IPFS
* BitTorrent

**Source of truth**:  Sharded across the nodes (typically with some overlap/redundancy).

**Censorship concerns**:  Each node could be censored by both the central authority as well as political authorities in their geographies, but none apply to the entire network.

**Pros**:

* Typically fairly cheap to operate (highly feasible for home users and non-commercial interests)
* A single failing node has no impact on the rest of the network
* Typically able to scale up cheaply due to _scatter-gather_ nature of data

**Cons**:

* More complicated to design
* Typically very rigid in what they are meant to accomplish
* Monetization options are typically highly limited


***

## Decentralized versus Distributed

These terms are sometimes confused as being synonymous but they are largely unrelated:

**Decentralized**:  Without central authority or centrally controlled source of truth.

**Distributed**:  Load is balanced across a network.

A key thing to remember is that most client-server systems are highly distributed, but not decentralized.  They internally create many copies of their data for redundancy and geo-locality but the single authority controls it.


## "Decentral-washing"

This term is sometimes applied to systems which are fully centralized client-server systems which vaguely state that they use "blockchain" or "IPFS" somewhere in the description of their stack.

These systems are either using a private blockchain for some part of their system's logic or may use a private IPFS swarm as a database but their source of truth is typically still controlled by a single authority and is usually not visible to external users.

Another common example of this is a system which uses completely traditional client-server data and application logic but mentions something about "backing-up" on a public blockchain or peer-to-peer storage system.  These systems don't rely on these external systems and usually don't update them correctly or consistently.  If you were to remove the _decentralized_ components, the system would work exactly the same way, typically at a lower cost.
