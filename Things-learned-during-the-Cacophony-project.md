This page includes some points which may be useful for other IPFS-based peer-to-peer projects:

* don't use "/diag/sys" to detect if the IPFS daemon is running - this **returns an error** on Windows systems even when running normally
* remember that you can't rely on a "**file not found**" error when looking something up in IPFS.  This manifests as a request based on a CID never returning (since "file not found" is essentially a special case of "you aren't looking hard enough").  However, some operations will take a long time based on actual work being done
    * for example:  Attempting to **pin a large file** may reach your timeout because it is taking a long time to transfer that much data _or_ because the file can't be found on the network
    * this means that you probably want **multiple timeout thresholds** for different operations:  Something like a file stat operation or IPNS lookup should be fast while something like pin should be allowed to take much longer
    * so long as you always **use a fast-fail file size check before a long-running pin** operation, this should allow you to distinguish between these failure modes, most of the time
    * [more information on the behavioural observations page](https://github.com/jmdisher/Cacophony/wiki/IPFS-Behavioural-Observations#what-happens-if-a-timeout-occurs-during-a-heavy-operation)
* just because you timeout looking up a CID now, doesn't mean it doesn't exist - **allow retries** later on, if the data keeps being relevant (it is important to have this kind of degraded mode where you can retry, later)
    * this seems to be **an issue with resolution of unpopular files**:  If your node isn't directly connected to the provider or a common intermediary, it might not have access to the part of the DHT where that CID record, or provider record, is stored
    * ideally, this kind of failure mode would be better described in IPFS documentation since it isn't uncommon for unpopular files and isn't obvious what is missing
* remember that pins are roots of the node's local object graph so you will need to **do any reference counting yourself**
* just because you unpin a CID, doesn't mean your node doesn't still have it and isn't still providing it.  You will need to explicitly **request a GC to clean it up**
* the IPFS daemon can sometimes **cause problem with home routers**, as many of them poorly handle lots of persistent connections
    * [more information on the behavioural observations page](https://github.com/jmdisher/Cacophony/wiki/IPFS-Behavioural-Observations#ipfs-breaking-your-internet-connection)
* while the IPFS daemon usually uses relatively little in the way of **CPU or memory**, it will periodically use lots of CPU time (across multiple cores) and occasionally will dramatically spike its memory usage
* there are multiple ways to **encode an IPNS key**:  base36 (starts with "k") seems to be common across most IPFS interfaces, at this point, but base58 (starts with "z") is common in some other utilities.  You probably want to pick a canonical answer for your application (Cacophony uses the base58 ("z") encoding for its string rendering in on-IPFS XML data)
* while CIDs are constant, IPNS provides a good way of creating a variable to dynamically point to CIDs which represent the "roots" of data structures
    * **IPNS records** only last for up to 24 hours, so be sure to republish them, periodically
    * a key design decision is how to use this variable:
        * **the root of each user** on the system (like Cacophony).  This works well when there is no other organizational structure being built on top of the user-base as it makes things like spam impossible and any leaked/lost key can only impact the single user's content
        * **the root of a shared data space** (I believe [Quiet](https://github.com/TryQuiet/quiet) uses this model).  This works well when this "owning user" can publish changes for a shared data application and has some back-channel through which they can receive data to add from their users