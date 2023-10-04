Just some notes of what I have noticed while using and experimenting with IPFS.

### What happens if a timeout occurs during a heavy operation?

It looks like the operation stops where it was.  This means that a `pin` operation (which is probably the only heavy operation which _could_ complete, other than `publish`) which times out will stop synchronizing the data, leaving it in whatever state it was in when the connection dropped.  There seems to be no asynchronous completion of the task (which makes sense, as it may have been interrupted for another reason).

However, large files are not treated as atomic units on IPFS.  Instead, they are a collection of blocks (as I recall, an IPFS block is 256 KiB).  This has the interesting consequence of meaning that retrying a heavy `pin` operation may result in success as it can effectively resolve the data transfer.

It doesn't appear as though these _indirect_ references are added to the list of indirect pins until after the top-level `pin` succeeds.  This makes direct interpretation of _in progress_ transfers difficult.  It may make sense to request the nodes within it and explicitly pin everything within, first, but that only creates more complexity in cleanup and doesn't address the fundamental problem of this being of an unknown time and something we don't want to fail.

**Consequence:** Cacophony should treat `pin` operations as needing a different timeout.  While the default read timeout of 1 minute is probably sufficient for most simple operations (if you can't `ls` a file in under a minute, it probably wouldn't succeed in an hour), the `pin` could easily take far longer to synchronize a large file.  So long as we only `pin` something we suspect does exist (since we typically `ls` it for the size, first), it is probably fine to use a different connection with a very high timeout for these expensive operations (~20 minutes?).

Ideally, we would be able to request the pin and asynchronously receive updates as to the status, thus avoiding a timeout and providing more information, but I don't think such a facility exists.


### How long does it take to find data?

In my various experiments with IPFS, I have noticed that times to find a given CID on the network (one which I know is offered by an online peer) can vary wildly when very few peers are providing it.  While this is usually within seconds, I have noticed it sometimes taking a little more than 30 minutes.

This problem is somewhat compounded by large files (the 30+ minute example was a 1+ GiB file), since they will require fetching several smaller leaf files.

Unfortunately it seems as though it is difficult to find out why the node is taking so long.  It isn't clear if it can't find the CID in the network's DHT (perhaps it hasn't yet discovered enough peers to have found one which knows about it), it can't find the peer dialing information in the network, or some other failure point.

**Consequence:** Cacophony shouldn't assume that a failed lookup will always be a failure.  As a result, followee refresh will consider such timeouts when fetching post meta-data to be temporary, and will retry them in the future.  Failure to fetch leaf data will result in it deciding not to cache that post's leaf data.  However, it will consider such a timeout on the core meta-data files to be a total failure and will retry, later.