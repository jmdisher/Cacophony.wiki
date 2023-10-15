This page includes some points which may be useful for other IPFS-based peer-to-peer projects:

* don't use "/diag/sys" to detect if the IPFS daemon is running - this returns an error on Windows systems even when running normally
* remember that you can't rely on a "file not found" error when looking something up in IPFS.  This manifests as a request based on a CID never returning (since "file not found" is essentially a special case of "you aren't looking hard enough").  However, some operations will take a long time based on actual work being done
    * for example:  Attempting to pin a large file may reach your timeout because it is taking a long time to transfer that much data or because the file can't be found on the network
    * this means that you probably want multiple timeout thresholds for different operations:  Something like a file stat operation or IPNS lookup should be fast while something like pin should be allowed to take much longer
    * so long as you always use a fast-fail file size check before a long-running pin operation, this should allow you to distinguish between these failure modes, most of the time
* IPNS records only last for up to 24 hours, so be sure to republish them, periodically
* just because you timeout looking up a CID now, doesn't mean it doesn't exist - allow retries later on, if the data keeps being relevant (it is important to have this kind of degraded mode where you can retry, later)
    * this seems to be an issue with resolution of unpopular files:  If your node isn't directly connected to the provider or a common intermediary, it might not have access to the part of the DHT where that CID record, or provider record, is stored
* remember that pins are roots of the node's local object graph so you will need to do any reference counting yourself
* just because you unpin a CID, doesn't mean your node doesn't still have it and isn't still providing it.  You will need to explicitly request a GC to clean it up
* the IPFS daemon can sometimes cause problem with home routers, as many of them poorly handle lots of persistent connections
* while the IPFS daemon usually uses relatively little in the way of CPU or memory, it will periodically use lots of CPU time (across multiple cores) and occasionally will dramatically spike its memory usage
* there are multiple ways to encode an IPNS key:  base36 (starts with "k") seems to be common across most IPFS interfaces, at this point, but base58 (starts with "z") is common in some other utilities.  You probably want to pick a canonical answer for your application (Cacophony uses the base58 ("z") encoding for its string rendering in on-IPFS XML data)
