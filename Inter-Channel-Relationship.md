Since Cacophony doesn't assume that there is any central server which owns all the data, each channel can be viewed as an independent data owner.  That is, each channel is the _central server_ for its own content.

However, as this would punish large channels for being popular and would cause data availability problems if they were ever offline, Cacophony instead **relies on the followers of a channel to shoulder some of that burden** for the channel, providing both some of the request servicing capability and also data availability redundancy which a popular channel would need.

This means that a Cacophony user is **always seeing data from their own cache** of the data from the channels they follow and that other followers may be served from this same cache.

## Followee Replicas

We will use a sequence of diagrams to describe this relationship.

To begin with, consider a channel hosting 2 posts ("Element 0" and "Element 1" - both with thumbnails and one with a video attachment).

The first user to start following them will request a copy of all of this data from the author so it can always view it locally.

![An author and a follower](img/followee-spread0.jpeg)

The second user to start following them will request a copy of this data, as well, but it can now receive the data from both the author and the old follower.

![An author and 2 followers](img/followee-spread1.jpeg)

This means that an increased follower count will increase the load on the author, but sub-linearly.  Additionally, the more followers a channel has, the more redundancy it has in the network, meaning the author's content is still accessible, even if they are temporarily offline.

## Do followees cache everything?

Another point of scalability for this system is that **only the author always hosts all of their own content**.  Followees cache a more restricted set.  **This includes the root node and other top-level meta-data documents**.  When looking at the list of actual _posts_ (`CacophonyRecord` instances), **a followee is currently set to cache all the post XML data** (which is typically only a few KiB per post) and a **random subset of the thumbnails and videos** attached to these (as these can easily be very large).

![What a followee caches](img/followee-fetch.jpeg)

This "random subset" is constructed to **favour the most recent posts**, when first fetching data and when fetching updates.  Additionally, **when the user's "followee cache" becomes full**, video and thumbnail data will be randomly evicted.  When combined, and applied to the entire network, these 2 heuristics result in a selection where redundant copies of all data elements become more likely as more followers replicate the data but redundant copies of the most recent entries are incredibly likely, even with very few followers.

This results in a statistically likely availability of data, proportional to how likely it is to be requested:

* **Popular channels** will have more requests but also more followers
* **Recent posts** are more likely to have more requests but will always have lots of replicas

The consequences of these decisions (which files to cache and how much space to reserve for this cache) has the following design and practical consequences:

* All meta-data files reachable from the author's published index are always **cached by all followers**.  This is because these are typically small and are needed by all followers in order to make decisions
* It is perfectly acceptable for a follower node to tightly restrict how much data it wants to cache in its local node.  This may be because they have configured a small cache or because they are following lots of channels and they all share this cache
* Ensuring a tighter video compression will result in smaller file sizes, **limiting the cache pressure** which your data applies to your followers, thus reducing the likelihood of cache eviction
* The **author always keeps a copy** of all of its reachable data (everything except for deleted files or old versions of meta-data files)
* The cache eviction algorithm **favours keeping the more recent posts** in the cache, as it assumes they will be in higher demand


## Viewing data not cached

The followee cache is meant as a form of _pro-active load-balancing_.  However, there are other paths to request data which it does not cover.  If the user tries to read data which doesn't belong to them and is not in the followee cache, then the [explicit cache](https://github.com/jmdisher/Cacophony/wiki/Implementation-Considerations#explicit-cache) is used, instead.

The key point to remember here is that the **followee cache is only populated** in response to new followees being added or existing followees publishing new content.  The **explicit cache** covers all other data request and caching cases.