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
