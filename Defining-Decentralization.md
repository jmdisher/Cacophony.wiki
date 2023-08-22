Decentralization is often either vaguely, incorrectly, or not at all defined.  This leads to some confusing communication about the topic.  As a result, this page serves as an attempt to define various system design strategies (some more decentralized than others) in order to provide a richer context for the discussion.

The types of systems we will define:

* Centralized client-server systems
* Federated systems
* Blockchain-based systems (programmable blockchains)
* Peer-to-peer systems

Some related ideas will also be discussed:

* Decentralized versus distributed
* "Decentral-washing"
* Cacophony

|Key criteria in examination|Definition|
|-|-|
|Source of truth|This is the data that an application actually relies on reading and updating as part of its normal operation.  This is as opposed to a **cache** (which is a partial subset of the source of truth used for optimization) or a **projection** (which is a read-only interpretation of the source of truth to speed up or simplify its interpretation)|
|Performance concerns|Points related to realistic performance of an application built using this design (in pure **response time** for read or write operations) as well as its scalability (describing the impact a large **number of concurrent users** would have on this performance)|
|Cost to operate|The cost to operate an application using such a design, considering per-user or per-installation cost as well as the cost of running the entire system|
|Design complexity|The difficulty in up-front design of such a system|
|Application flexibility|What kinds of limits a given design puts on the kinds of practical applications can be built using it|
|Reliability to users|How safe the assumption that "what works today will work tomorrow" is for the system's users|
|System stability|How the system degrades when there are problems|
|Censorship concerns|Notes around what control the application provider or external political authorities have over what the users of a system can do or what information can be transmitted|
|Monetization opportunities|Opportunities for an application provider, or potentially a user, to derive monetary income from the system|


# Centralized client-server systems

All the data and user management is controlled and owned by a single central authority.

![Client-server System](img/client-server.jpeg)

**Examples**:

* Most websites operating today

**Source of truth**:  Single-owner data centre.

**Pros**:

* **Performance concerns**:  Performance is usually good as the central authority controls the entire system and is only bound by what can be done in a data centre and what bandwidth or latency characteristics define the network between the server and client devices
* **Design complexity**:  Little up-front design required (although local data migration may be required when changes are made)
* **Application flexibility**:  Virtually any kind of system can be built this way
* **Monetization opportunities**:  Easily monetized by the central authority as they have control over the users and, typically, ownership of their data or means of productivity

**Cons**:

* **Cost to operate**:  Quite expensive to operate non-trivial applications (not feasible for most non-commercial use-cases, especially when operated at scale)
* **Reliability to users**:  Changes to offering/pricing can make this a risk to the clients (lock-in)
* **Reliability to users**:  The client has no control over security of their data or user credentials
* **System stability**:  Any problem in the system typically brings down or disrupts the system for all users
* **Censorship concerns**:  Highly censored by both the central authority as well as political authorities in both server and client geographies


# Federated Systems

These systems typically operate much like client-server systems, except that there isn't a single authority, but many.  These servers communicate via the protocol which defines the federation but are otherwise independent.

![Federated System](img/federated-servers.jpeg)

**Examples**:

* E-Mail
* Jabber
* (some single sign-on systems are arguably federated parts of centralized systems)

**Source of truth**:  Sharded across federation (minimal/no overlap/redundancy).

**Pros**:

* **Performance concerns**:  Generally performs well within each server, although cross-server varies by application
* **Cost to operate**:  Typically fairly cheap to operate individual servers (usually feasible for home users and non-commercial interests)
* **Reliability to users**:  Individual clients aren't locked-in to a single server or service provider
* **System stability**:  A single failing server has no impact on the users of other servers
* **Censorship concerns**:  Each server could be censored by both the central authority as well as political authorities in their geographies, but none apply to the entire network

**Cons**:

* **Design complexity**:  More complicated to design
* **Application flexibility**:  Typically very rigid in what they are meant to accomplish
* **Reliability to users**:  At risk of "embrace, extend, extinguish" by large players entering the federation


# Blockchain-based Systems

These systems may present themselves to users as traditional client-server systems but, if they are made correctly, are not associated with any particular server instance and any user could theoretically interact with the application, themselves.

In these systems (specifically programmable blockchains), the client signs the transaction associated with the change being made, and submits that to a gateway/node which will replicate the transaction to the nodes where new blocks are being mined.  The server hosting the application listens to changes in state in the relevant on-chain program(s) to update its own state.

![Blockchain-based System](img/blockchain-mediated.jpeg)

**Examples**:

* BitCoin (a good example of a blockchain but this applies more to programmable blockchains)
* Ethereum (or other)-based DAO (Decentralized Autonomous Organization)

**Source of truth**:  The blockchain (physically replicated by all nodes on the network).

**Pros**:

* **Reliability to users**:  All clients maintain complete control of their identity and on-chain assets (if made correctly)
* **Reliability to users**:  In many cases, the system cannot be changed so clients can depend on it operating forever
* **System stability**:  There is no single server to fail, so long as the network is stable
* **Monetization opportunities**:  Monetization by the original creator, and sometimes even users, is theoretically possible
* **Censorship concerns**:  Censoring data on a public blockchain is generally not feasible without blocking the system completely (not just censoring a transaction or application but the entire network).  Transaction-level censorship could be possible if the miners were colluding to control block production

**Cons**:

* **Performance concerns**:  Single transaction round-trip is slow, expensive, and may have complex consistency characteristics
* **Performance concerns**:  Unsolvable scaling difficulties shared by all users
* **Cost to operate**:  Running a single node is usually only slightly more expensive than a typical application server but the transaction cost is paid by the users, directly
* **Design complexity**:  Generally completely inflexible, once deployed
* **Application flexibility**:  Narrow use-cases restricted to mostly on-chain problem spaces


# Peer-to-peer Systems

These are systems which have no notion of the distinction between _server_ and _client_, treating them both as merely _nodes_ on the network.  While the bootstrapping of these networks typically has a quasi-centralized shape, there is nothing special about the _bootstrap nodes_ other than they are likely to be online (and can be ignored by any users with no adverse effects).

![Peer-to-peer System](img/peer-to-peer.jpeg)

**Examples**:

* IPFS
* BitTorrent

**Source of truth**:  Sharded across the nodes (typically with some overlap/redundancy).

**Pros**:

* **Performance concerns**:  Typically able to scale bandwidth cheaply due to _scatter-gather_ nature of data
* **Cost to operate**:  Typically fairly cheap to operate single nodes (highly feasible for home users and non-commercial interests)
* **System stability**:  A single failing node has no impact on the rest of the network
* **Censorship concerns**:  Each node could be censored by both their operators as well as political authorities in their geographies, but none apply to the entire network

**Cons**:

* **Performance concerns**:  Finding data through the network can take a great deal of time unless it is _popular_ enough to be known by much of it
* **Design complexity**:  More complicated to design
* **Application flexibility**:  Typically very rigid in what they are meant to accomplish
* **Monetization opportunities**:  Monetization options are typically highly limited


***

## Decentralized versus Distributed

These terms are sometimes confused as being synonymous but they are largely unrelated:

**Decentralized**:  Without central authority or centrally controlled source of truth.

**Distributed**:  Load is balanced across a network.

A key thing to remember is that most client-server systems are highly distributed, but not decentralized.  They internally create many copies of their data for redundancy and geo-locality but the single authority controls it.


## "Decentral-washing"

This term is sometimes applied to systems which are fully centralized client-server systems which vaguely state that they use "blockchain" or "IPFS" somewhere in the description of their stack.

These systems are either using a private blockchain for some part of their system's logic or may use a private IPFS swarm as a database but their source of truth is typically still controlled by a single authority and is usually not visible to external users.  In this case, the system is not decentralized, at all, and is just a traditional client-server system with a slow and gratuitously complicated back-end.

Another common example of this is a system which uses completely traditional client-server data and application logic but mentions something about "backing-up" on a public blockchain or peer-to-peer storage system.  These systems don't rely on these external systems and usually don't update them correctly or consistently.  If you were to remove the _decentralized_ components, the system would work exactly the same way, typically at a lower cost.


## Cacophony

Cacophony aims to be purely peer-to-peer in design.  You run the node software locally, which relies on a local IPFS node, and serves its interface on the loopback IP address.

Your data and channel identity (private key) remain on your local system, with data replicas served to follower users via the IPFS peer-to-peer network.

There is no central authority and you are in direct personal control over your content and experience.