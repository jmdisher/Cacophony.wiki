While IPFS generally works quite well, problems related to it can be difficult to diagnose/realize.

The [IPFS Troubleshooting](https://docs.ipfs.io/how-to/troubleshooting/#check-that-your-ipfs-daemon-is-running) page is good starting-point, so be sure to check on that.


## IPFS Breaking your Internet Connection?

If you are finding your internet connection going down after running the IPFS node for a while, you are not alone.  This seems to be related to limitations in many consumer home routers when using systems which open lots of peer-to-peer connections (BitTorrent, IPFS, Blockchain nodes, etc).

[There is an issue about this on the IPFS GitHub](https://github.com/ipfs/go-ipfs/issues/3320) and the user **kakra** proposed a solution which worked for me (not perfect but fewer router crashes).  Modify your IPFS config file's `ConnMgr` stanza to look like this (reduces some limits):

```
    "ConnMgr": {
      "GracePeriod": "60s",
      "HighWater": 200,
      "LowWater": 150,
      "Type": "basic"
    },
```

More information on this section of the config file can be found in the [Go-IPFS docs for Swarm.ConnMgr](https://github.com/ipfs/go-ipfs/blob/master/docs/config.md#swarmconnmgr).


## Other users failing to resolve your public key?

This is partly based on how IPNS manages its storage, where a published key typically won't remain on the network for more than 24-hours.

Cacophony has an option to refresh this for you: `java -jar Cacophony.jar --republish`

Of course, when running Cacophony in interactive mode (`java -jar Cacophony.jar --run`), this is periodically performed, automatically.


## Other users failing to fetch any of your data?

If another user can resolve your key but times-out while trying to fetch your data, this may mean that your node is inaccessible.

This usually happens because your node being behind a NAT but IPFS can normally get around this, via UPnP.  In my experience, this is can fail because of rebooting the router but not restarting the IPFS daemon (it seems to only setup UPnP when first starting).

You can check that peers are able to connect to your IPFS daemon by running `ipfs swarm peers --direction` and verifying that some are `inbound`.  Cacophony requires that your IPFS node can be accessed by external peers.


## Failure to refresh followee data, despite them being online?

[IPFS can sometimes take a long time to find data](https://github.com/jmdisher/Cacophony/wiki/IPFS-Behavioural-Observations#how-long-does-it-take-to-find-data).  Cacophony accounts for this by failing the refresh on partial data timeouts, so that it can retry later, instead of reporting a partial success with some data missing/broken.

If they are still online and still updating their IPNS key, the data should eventually find its way around the network.

This problem should be less common for channels which have many replicas.