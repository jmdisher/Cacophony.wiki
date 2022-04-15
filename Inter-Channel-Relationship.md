Since Cacophony doesn't assume that there is any central server which owns all the data, each channel can be viewed as an independent data owner.  That is, each channel is the _central server_ for its own content.

However, as this would punish large channels for being popular and would cause data availability problems if they were ever offline, Cacophony instead relies on the followers of a channel to shoulder some of that burden for the channel, providing both some of the request servicing capability and also data availability redundancy which a popular channel would need.

This means that a Cacophony user is always seeing data from their own cache of the data from the channels they follow and that other followers may be served from this same cache.

## Illustration

We will use a sequence of diagrams to describe this relationship.

To being with, consider a channel with a single post in its stream (all other meta-data has been combined as "meta-data", for simplicity - 0 to make the version clearer).

[![An author and a follower](img/inter-channel0.jpg)](svg/inter-channel0.svg)

The first channel to start following them (called "Follower 0") will request a copy of all of this data from the author so it can always view it locally.

[![An author and 2 followers](img/inter-channel1.jpg)](svg/inter-channel1.svg)

The second channel to start following them (called "Follower 1") will request a copy of this data, as well, but it can now receive the data from both the author and Follower 0.

This means that an increased follower count will increase the load on the author, but sub-linearly.  Additionally, the more followers a channel has, the more redundancy it has in the network, meaning the author's content is still accessible, even if they are temporarily offline.

So, what happens when the author makes a new post?  Do the followers need full copies of all the data the author is providing?

This diagram shows what could happen in that situation:  The author makes a new post ("Element 1"), thus causing the update to its meta-data ("Meta-data1") to be published so the other followers can see the new content.  They will replicate this content (each getting some of the data from the author and some potentially from each other, depending on network topology and timing) but this diagram shows some consequences which can arise from doing this.

[![New updates split over the network](img/inter-channel2.jpg)](svg/inter-channel2.svg)

There is a lot happening in the above diagram so lets break it down:

* "faded" boxes represent data elements a given node knows about but does not have cached locally
* author has made a new post with both 720p and 1080p versions, thus causing it to create "Meta-data1" and publish this
* Follower 1 sees the update but only wants the 720p version of files, as it wants to save local space
* Follower 1 additionally decides to purge all the data from Element 0 in order to keep its cache small
* Follower 2 sees the update but only wants the 1080p version, as it has no interest in caching small files

The consequences of these decisions (which files to cache and how much space to reserve for this cache) has the following design and practical consequences:

* All meta-data files reachable from the author's published index are always cached by all followers.  This is because these are typically small and are needed by all followers in order to make decisions
* Providing too many video sizes or encodings can split the utility of your followers since they will only cache what they are interested in, thus splitting this potential redundancy across many different data options
* It is perfectly acceptable for a follower node to tightly restrict how much data it wants to cache in its local node.  This may be because they have configured as small cache or because they are following lots of channels and they all share this cache
* Ensuring a tighter video compression will result in smaller file sizes, limiting the cache pressure which your data applies to your followers, thus reducing the likelihood of cache eviction
* The author always keeps a copy of all of its reachable data (everything except for deleted files or old versions of meta-data files)
* The cache eviction algorithm favours keeping the more recent posts in the cache, as it assumes they will be in higher demand
