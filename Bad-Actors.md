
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
