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


## Issues with IPFS?

While IPFS generally works quite well, problems related to it can be difficult to diagnose/realize.

The [IPFS Troubleshooting](https://docs.ipfs.io/how-to/troubleshooting/#check-that-your-ipfs-daemon-is-running) page is good starting-point, so be sure to check on that.


### IPFS Breaking your Internet Connection?

If you are finding your internet connection going down after running the IPFS node for a while, you are not alone.  This seems to be related to limitations in many consumer home routers when using systems which open lots of peer-to-peer connections (BitTorrent, IPFS, Blockchain nodes, etc).

[There is an issue about this on the IPFS GitHub](https://github.com/ipfs/go-ipfs/issues/3320) and the user **kakra** proposed a solution which seems to provide some relief (not perfect but fewer router crashes).  Modify your IPFS config file's `ConnMgr` stanza to look like this (reduces some limits):


```
    "ConnMgr": {
      "GracePeriod": "60s",
      "HighWater": 200,
      "LowWater": 150,
      "Type": "basic"
    },
```

More information on this section of the config file can be found in the [Go-IPFS docs for Swarm.ConnMgr](https://github.com/ipfs/go-ipfs/blob/master/docs/config.md#swarmconnmgr).


### Other users failing to resolve your public key?

This is partly based on how IPNS manages its storage, where a published key typically won't remain on the network for more than 24-hours.

Cacophony has an option to refresh this for you: `java -jar Cacophony.jar --republish`

Of course, when running Cacophony in interactive mode (`java -jar Cacophony.jar --run`), this is periodically performed, automatically.


### Other users failing to fetch any of your data?

If another user can resolve your key but times-out while trying to fetch your data, this may mean that your node is inaccessible.

This usually happens because your node being behind a NAT but IPFS can normally get around this, via UPnP.  In my experience, this is can fail because of rebooting the router but not restarting the IPFS daemon (it seems to only setup UPnP when first starting).

You can check that peers are able to connect to your IPFS daemon by running `ipfs swarm peers --direction` and verifying that some are `inbound`.  Cacophony requires that your IPFS node can be accessed by external peers.


### Failure to refresh followee data, despite them being online?

[IPFS can sometimes take a long time to find data](#how-long-does-it-take-to-find-data).  Cacophony accounts for this by failing the refresh on partial data timeouts, so that it can retry later, instead of reporting a partial success with some data missing/broken.

If they are still online and still updating their IPNS key, the data should eventually find its way around the network.

This problem should be less common for channels which have many replicas.

