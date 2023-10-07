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


## How are users "incentivized" to store data?

A common talking-point which comes up with IPFS uses is how to "incentivize" participants to pin data on the network (for example, much of [FileCoin](https://filecoin.io/) is based around addressing this concern).

Cacophony doesn't make any explicit attempt to do this for 2 reasons:

1. Cacophony is completely peer-to-peer, so there is no distinction between "storage owner" and "user" (as everyone participating is both)
1. Cacophony is primarily intended for sharing video data which normally fits poorly with the characteristics of IPFS.  To address this poor fetch/seek performance, Cacophony only ever serves data which it has pinned locally.  Thus, this is an attempt to turn a weakness into a strength:  The solution to the problem of unreliable data latency _is_ the incentive to store the data.

While it would still be possible for someone to modify Cacophony or IPFS to NOT do this local pinning, or to store data locally but not provide it, there is minimal reason for the user to desire this outcome and would require them expending manual effort to create such an operational mode (they would have to modify the IPFS implementation).  So long as the system is not dominated by users performing this kind of "leeching" behaviour, any impact from a few bad actors should be minimal (and they are mostly harming their own experience).


## How are "bad actors" handled?

There are a few ways Cacophony or IPFS could be modified in order to increase the load on the system for nefarious purposes.  Cacophony doesn't seek to explicitly stop these but does provide explanations for how they shouldn't benefit an attacker, in the common case.  A few of these concerns are described here.


### Changing IPFS behaviour to not provide data

This is probably the most obvious concern as some **network configurations may trigger this, by accident**.

In this approach (a traditional sort of _leeching attack_), Cacophony works as normal but the IPFS node is modified or **restricted such that it will never provide its cached data to other users**.  While doing this has minimal benefit to the user (as their upstream bandwidth isn't typically of concern to them), it would increase the bandwidth burden on the other users in the network, as they would provide the original data replicas to the leeching user but it would never go on to handle future requests from other users.

While the network can typically view follower participants as an _investment_ (provide copies for one user to avoid providing copies to multiple users later), this case would be purely a loss (provide the one set of copies for no later offload benefit).

A user in this situation would also never be able to provide data related to their own channel as there is no difference between data they posted versus data they replicated from someone they are following, from the perspective of IPFS.


### Changing Cacophony behaviour to not cache any data

This concern would require modifying Cacophony to not pin any local data it is caching, **pulling all data directly across the network**.  If this were a viable use-case, it would be similar to the previous but further punished by repeated data accesses (or further minimized by not viewing most of the data which would otherwise be cached).

However, this attack wouldn't benefit the user performing it because it would result in a terrible user experience.  This is a case of **making a weakness into a strength** since IPFS is poorly suited for streaming video (it doesn't always fetch data in order and it can't reasonably seek through a stream of remote data).  Cacophony relies on local data caching in order to provide a responsive and reliable user experience so bypassing this would result the system running very poorly for the attacker.

As this wouldn't benefit the user, it would only be viable as a stand-alone denial-of-service attack.  However, it would be less effective than most other similar attacks since **it may need to attack a large number of nodes** (the benefit of the distributed system).

