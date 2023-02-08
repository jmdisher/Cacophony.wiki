A common talking-point which comes up with IPFS uses is how to "incentivize" participants to pin data on the network (for example, much of [FileCoin](https://filecoin.io/) is based around addressing this concern).

Cacophony doesn't make any explicit attempt to do this for 2 reasons:

1. Cacophony is completely peer-to-peer, so there is no distinction between "storage owner" and "user" (as everyone participating is both)
1. Cacophony is primarily intended for sharing video data which normally fits poorly with the characteristics of IPFS.  To address this poor fetch/seek performance, Cacophony only ever serves data which it has pinned locally.  Thus, this is an attempt to turn a weakness into a strength:  The solution to the problem of unreliable data latency _is_ the incentive to store the data.

While it would still be possible for someone to modify Cacophony or IPFS to NOT do this local pinning, or to store data locally but not provide it, there is minimal reason for the user to desire this outcome and would require them expending manual effort to create such an operational mode.  So long as the system is not dominated by users performing this kind of "leeching" behaviour, any impact from a few bad actors should be minimal (and they are mostly harming their own experience).