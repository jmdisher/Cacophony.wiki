This document is meant as a high-level jumping-off point into understanding Cacophony.  It assumes some minimal familiarity with IPFS and basic understanding of network software, but nothing in deep detail.  This is written based on [the 2.1 release](https://github.com/jmdisher/Cacophony/releases/tag/v2.1).


## What is this?

Cacophony is an experiment in building a "Decentralized YouTube".  That is, it is meant for sharing videos between users who know about each other ("follow" each other - similar to a "subscription" in other systems) **without any central server or user management system**.

A user can post a video to their channel and those following them will receive a copy.  The original author only needs to handle a fraction of this bandwidth cost as their followers help them shoulder the burden of distributing it to their entire follower base.  Additionally, the followers will be able to discover when new videos are posted without any central management system.

It accomplishes these goals by sitting directly on top of IPFS.


### Goals within scope

These are the goals which were considered within scope to solve within the Cacophony experiment:

* share video/audio/blog content without central storage location
* have some solution to different resolutions
* consume content from other users without central user database
* share content to other users such that the bandwidth cost scales sub-linearly relative to consumer count


### Out of scope

These concerns are considered out of scope for Cacophony (at least so far):

* user search
  * there is no central user database so nowhere to "search"
  * this more-closely resembles the open internet where some kind of search engine may be useful
  * users can _recommend_ a channel, which allows for a rudimentary user web
  * in 3.1, changes to the data model may allow some minimal user discovery
* content search
  * there is no central storage location so nowhere to "search"
  * this more-closely resembles the open internet where some kind of search engine may be useful
* feedback/discussion capability
  * the content is owned by the user and is stored as immutable on IPFS so other users can't write to it
  * in 3.1, changes to the data model may allow the emergence of something akin to a _discussion thread_
* access restriction
  * the assumption is that this is only intended for sharing public content
  * as their is no central data owner, access restrictions would require a sort of data element encryption, which is out of scope
* mobile phones and tablets
  * both IPFS and Cacophony assume that they are running on a full computer.  While modern smart phones easily could run these systems from a hardware perspective, the vendors of these devices have locked them down to the point where this isn't an option
  * this would likely require a centralized gateway to be constructed


### What is IPFS?

IPFS stands for "InterPlanetary File System" and it provides a way to store and access key-value data (essentially a file name and contents) across a peer-to-peer network, instead of using a centralized data storage host.

More information on IPFS can be found here:  [https://ipfs.tech/](https://ipfs.tech/).

To touch on the most **basic usage**:  If users A and B are both running IPFS nodes on their systems and user A uploads a file, their node will give them a name for that file (technically a _hash_).  User B can then ask their node for the file with that name and they will receive a copy without any special central server.  They have this capability just by both running the software and being attached to the internet.


### What does "Decentralized" mean?

This basically means that the there is **no central storage or user management authority**.  That is, **no specific web site or company** running this.

While IPFS is inherently decentralized, some of the applications which use it still function in a mostly centralized way (as in, they still have a central server and often a central company or group of people who authorize the _blessing_ of the data they use as _authoritative_).  Cacophony, on the other hand, is **designed to be purely decentralized**, sitting directly on top of a locally-running IPFS node and depending on no central server or organization.

More details on the distinction between client-server and peer-to-peer are discussed here:  [Peer-to-Peer-versus-Client-Server](/jmdisher/Cacophony/wiki/Peer-to-Peer-versus-Client-Server)

The [home wiki page also discusses decentralization](/jmdisher/Cacophony/wiki#what-does-decentralized-mean)


## How does it work?

Fundamentally, Cacophony stores 2 kinds of information:

1. "Leaf" data files:  These are the actual videos, audio clips, or images being shared and represent the bulk of the data in the system.
1. "Meta-data" XML files:  These files are small, describing the user and the list of videos they have posted.  They are used to find the leaf files and their descriptions.

All the meta-data and leaf files are reachable from the top-level meta-data "root", which is signed by the user's **private key**.  The corresponding **public key** is also how the users are identified, since there is no centralized user management.  See the [appendix for public-private keys](https://github.com/jmdisher/Cacophony/wiki/Introductory-Summary/_edit#public-private-keys) for an explanation of what this means.

[![Basic sketch of user meta-data](img/high-level-data.jpg)](svg/high-level-data.svg)


### How does a follower get the data?

The start of the process is that a follower **resolves the user's public key**.  This will give them the name of the most recent meta-data root file published by the user.

From this point, the follower requests a copy of **all of the meta-data**.  Then, it selects a **subset of the user's posts** and requests a copy of the leaf data elements connected to it.

Periodically, Cacophony checks to see if the meta-data root for the user has changed.  If so, it will copy the new meta-data, release the old copies, and select a subset of the posts added to copy (meaning it will request the associated leaf files).  The approach it uses to select the posts will favour the most recent ones.


### Where is the data stored and where does it come from?

**Every Cacophony user is running a copy of IPFS locally**.  The data they have posted or the data they have copied as a follower is **stored on their machine** in a location managed by the IPFS node software.

When a follower requests a copy of this data, **any node which has a copy can respond**.  This means the original author or any of their followers.  As a result, following a user does quite literally _support_ their content as it allows the follower to shoulder some of their bandwidth burden.

Additionally, since copies of the data can be found on so many different nodes, it means that any one of them (even the author) being offline doesn't mean that the data is inaccessible.  **The more followers they have, the more redundant copies exist across the internet**.

[![Data distributed across followers on the network](img/distributed-replication.jpg)](svg/distributed-replication.svg)


### How does this differ from centralized models?

This purely peer-to-peer approach is very different from how centralized websites work, from the outside, but oddly similar to how they work, from the inside.  In effect, **Cacophony allows that model to be turned inside out**.

In a centralized model, a client requests a resource from a central website but this is really just a gateway into that organization's stored data.  For locality-based performance, but also redundancy and availability reasons, the organization already stores multiple copies of their data around the world.

In a sense, Cacophony resembles how such a system would work if the centralized gateways did not exist and the data replicas were stored on the clients.  This is consistent with general peer-to-peer philosophy where all participants are simultaneously servers and clients.


## How do I get started?

Take a look at the [Getting Started](/jmdisher/Cacophony/wiki/Getting-Started) page to see detailed instructions around how to start using the system.


## What about bad actors?

There are a few ways Cacophony or IPFS could be modified in order to increase the load on the system for nefarious purposes.  Cacophony doesn't seek to explicitly stop these but does provide explanations for how they shouldn't benefit an attacker, in the common case.  A few of these concerns are described here.


### Changing IPFS behaviour to not provide data

This is probably the most obvious concern as some **network configurations may trigger this, by accident**.

In this approach (a traditional sort of _leeching attack_), Cacophony works as normal but the IPFS node is modified or **restricted such that it will never provide its cached data to other users**.  While doing this has minimal benefit to the user (as their upstream bandwidth isn't typically of concern to them), it would increase the bandwidth burden on the other users in the network, as they would provide the original data replicas to the leeching user but it would never go on to handle future requests from other users.

While the network can typically view follower participants as an _investment_ (provide copies for one user to avoid providing copies to multiple users later), this case would be purely a loss (provide the one set of copies for no later offload benefit).

A user in this situation would also never be able to provide data related to their own channel as there is no difference between data they posted versus data they replicated from someone they are following, from the perspective of IPFS.


### Changing Cacophony behaviour to not cache any data

This concern would require modifying Cacophony to not pin any local data it is caching, **pulling all data directly across the network**.  If this were a viable use-case, it would be similar to the previous but further punished by repeated data accesses (or further minimized by not viewing most of the data which would otherwise be cached).

However, this attack wouldn't benefit the user performing it because it would result in a terrible user experience.  This is a case of **making a weakness into a strength** since IPFS is poorly suited for streaming video (it doesn't always fetch data in order and it can't reasonably seek through a stream of remote data).  Cacophony relies on local data caching in order to provide a responsive and reliable user experience so bypassing this would result the system running very poorly.

As this wouldn't benefit the user, it would only be viable as a stand-alone denial-of-service attack.  However, it would be less effective than most other similar attacks since **it may need to attack a large number of nodes** (the benefit of the distributed system).


## Scalability concerns

Fundamentally, **Cacophony is an experiment** to observe how systems like IPFS could potentially be used to handle bandwidth-heavy decentralized use-cases.  So, the scalability concerns haven't been studied in great detail as it exists to demonstrate how they may practically manifest.  However, there are a few areas of interest worth mentioning.


### Storage

It isn't yet obvious how to optimally use the storage on each participant's machine to best distribute data replicas across the network.  However, the raw storage capacity of even low-end consumer PCs have a lot of space to work with (typically over 512 GB), **much of which they don't use**.

In terms of what storage each user needs, they would need to store all of their own videos and some subset of the videos from those they follow.


### Bandwidth

It is unknown how well this system will work on a variety of consumer internet connections, with very **different upstream bandwidth capacities**.

The main concern is with the number of uploaded copies the original author needs to provide.  Given that each follower also handles some of that burden, this should scale very well (something similar to `O(log(n))`).


### Distributed hash table

The core data structure all IPFS use-cases depend on is the distributed hash table (DHT).  It is unknown how well this data structure scales when populated with **lots of replicas of small files**.  Cacophony is an example use-case to further explore this.


### IPNS

IPNS (full name _InterPlanetary Naming System_) is the system Cacophony uses to publish new root meta-data for other users to find, via its **public key**.  While this structure should scale well (each key only stores a single piece of data) and can degrade if need be (the entries in this system are short-lived - typically ~24 hours), it isn't yet obvious how this system would respond to a large number of keys being periodically refreshed.


## Current limitations and future plans

Cacophony is, at its heart, an experiment and attempt to bolster conversation around **fully peer-to-peer decentralized applications**.  As such, it is more of an evolving tech demo than a traditional user product.  This means that there are ideas for the future to increase both usability but also efficiency and capability.


### Discoverability

Currently, **finding other users on the system is difficult**.  Aside from finding their public key in some other location, where you already know them, the only way users can find each other is via the users recommended by users they are already following.

There are some [discussions underway related to data model changes](/jmdisher/Cacophony/discussions/3) which may allow for more complex data references within the user meta-data, allowing for easier user **discovery and more complex interactions**, directly within the decentralized data model.

[![User C can see B via recommendation, but that is all](img/follow-recommend.jpg)](svg/follow-recommend.svg)


### Cache flexibility

Currently, the **local data cache is fairly rigid** in that it only replicates the followee data it decides it should cache but doesn't allow the user any ability to cache additional data for local use.  This renders the system unable to handle any but the simplest use-cases.  **The plans for version 3.0 are largely based around addressing this**.


##  Appendix

### Public-private Keys

This document refers to **public keys** and **private keys**.  While this is a complicated topic, only a basic understanding is required to know how they are used by IPFS and Cacophony.

These keys are **produced as a pair**, and are used with **cryptographic signatures**.  These signatures are small pieces of data **created** by applying the private key to a piece of data you want to sign.  Anyone with the public key can use it to **validate** that the signature was applied by the corresponding private key **without** being able to produce the signature, itself, or have any knowledge of the private key.

This usage is common when the creator of a piece of data wants to **prove to others that the data hasn't changed** since they created it.

**Cacophony users** request that IPFS **sign their data** using the private key and their **followers can then look this up and validate it using the public key**.  This is why users are identified by their public keys.