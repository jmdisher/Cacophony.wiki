Some notes related to decisions made in the Cacophony implementation.

Note that this project is intended as a test-bed for not only decentralized networks and IPFS, but also other data management and software design ideas.  As a result, the decisions made won't always seem to be the most obvious answers (the _scenic route_ is sometimes taken, instead of a straight line).


## On-IPFS versus local data

There are 2 different contexts where Cacophony data is discussed:

* On-IPFS:  The actual XML data structures, defined by XSD, and stored on IPFS for communicating the data between Cacophony channels.  This is the common dialect that all Cacophony-related software must share.  In a sense, it could be considered the _Cacophony protocol_.  [Types related to on-IPFS data model](https://github.com/jmdisher/Cacophony/tree/master/src/com/jeffdisher/cacophony/data/global)
* Local data:  The data which a Cacophony instance stores on the local file system which it uses to know how it is configured and what data it understands on the IPFS node.  This data only matters to the Cacophony reference implementation running locally.  [The top-level local data codec class](https://github.com/jmdisher/Cacophony/blob/master/src/com/jeffdisher/cacophony/data/LocalDataModel.java)

The Cacophony local data model seeks to avoid duplication, wherever possible.  As a result, any information which is known to exist on the local IPFS node is NOT stored in the local data model.  This is done to keep data small (avoid duplicating the large leaf data elements) but also to avoid needing to rationalize redundant views of the same data (a problem which can happen in a duplication system but has no logical rationale).

This means that the local model is very small (aside from draft storage, the rest of the system typically only stores a few kilobytes) but also has the consequence of needing to consult the local IPFS node for reading data.

Of specific note here is the data reachable from a given user's root CID:  The root is stored in the local data but everything reachable from it only exists on the IPFS node.


## Local data event stream

The local data storage is composed of 2 kinds of data:  (1) The local data stream and (2) the local drafts.  The drafts are largely disconnected from the local data stream and not discussed here.

The local data is stored much like an event stream.   This was done to avoid versioning complex serialized representations (as versioning each event in the stream is trivial) and to increase the versatility of how to interpret the data.

This means that the model is read at start-up to create the data projections for the running system and is re-saved when shutting down.

In future, this may also be used to permit various kinds of transactional storage actions and durability, but these concerns aren't typically important for local application storage so they have not been pursued yet.


## WebSocket-based UI updates

The Cacophony UI uses a combination of WebSockets and REST calls to fetch data to display as well as to request changes to happen in the system.

While this approach likely cannot be used by traditional web front-ends (since they expect to carry many concurrent users and likely don't want the cost of the persistent socket for each of them), it does allow the front-end to be built in more the style of a traditional desktop application:  Instead of polling for data model updates, it can be directly notified when the underlying data model changes.

To this end, WebSockets are used in cases where data is _changing_ (list of posts associated with a user, replies to a post, status of the system, etc) and REST calls are used for requesting actions to take place on the server or for fetching specific pieces of data.

For example, a WebSocket may be opened to listen for updates to a user's list of posts, a REST call may request that the user be polled, the new post CID which arrives on the WebSocket is then resolved to the actual post content via another REST call.


## On-IPFS XSD schema and generated glue

The on-IPFS data model uses XML.  This is partly due to it being language-agnostic (as opposed to JSON which contains some JavaScript _isms_), being well-supported across different environments for a long time, and having a well-defined schema definition language (XSD) which can be used to encode many of the data rules declaratively.

The schema files for version 2 of the on-IPFS data model can be found here:  https://github.com/jmdisher/Cacophony/tree/master/xsd
The schema files for version 1 of the on-IPFS data model can be found here:  https://github.com/jmdisher/Cacophony/tree/master/xsd/global

The script which is run locally to generate the glue code can be found here:  https://github.com/jmdisher/Cacophony/blob/master/src/generate_data.sh

The `GlobalData` and `Abstract*` helpers for serializing/deserializing/wrapping the glue objects can be found here:  https://github.com/jmdisher/Cacophony/tree/master/src/com/jeffdisher/cacophony/data/global


## Cacophony "Commands"

Cacophony is mostly designed around the idea that high-level "Command" objects encapsulate the meaning of an operation.  This can be a data reading operation or a mutative action.  These commands can be created for different reasons and run in different contexts but they should encapsulate the high-level meaning of what is being done.

These commands are implementations of the `ICommand` interface and can mostly be found here:  https://github.com/jmdisher/Cacophony/tree/master/src/com/jeffdisher/cacophony/commands

An example of running such a command in the simple command-line mode can be found here:  https://github.com/jmdisher/Cacophony/blob/a96c9748e51c64453835f5ce30221bf3781be44c/src/com/jeffdisher/cacophony/Cacophony.java#L141

The [interactive server](https://github.com/jmdisher/Cacophony/blob/master/src/com/jeffdisher/cacophony/interactive/InteractiveServer.java) synthesizes these command objects for some of its operations, as well.  For example, here is a case where the REST entry-point for editing a post uses the same command as the command-line:  https://github.com/jmdisher/Cacophony/blob/a96c9748e51c64453835f5ce30221bf3781be44c/src/com/jeffdisher/cacophony/interactive/POST_Form_EditPost.java#L51


## IO Scheduling

The IPFS library Cacophony uses for interacting with the local node provides a simple synchronous interface over the IPFS node's API server.  As these operations are network-bound, we want to be able to run many concurrently.  In order to support this, while still exposing a largely synchronous abstraction, we use `futures` returned by the [MultiThreadedScheduler](https://github.com/jmdisher/Cacophony/blob/master/src/com/jeffdisher/cacophony/scheduler/MultiThreadedScheduler.java).

Additionally, we must consider how most of the IPFS operations fail as a timeout.  For example, trying to `pin` a CID which doesn't exist will just result in the node searching for it on the network, forever.  Note that this is the nature of the type of system that IPFS is:  Not all of the data model is in a single place so there isn't exactly a "file not found" result, more of a "you aren't looking hard enough".

Cacophony handles this case by using different timeout thresholds for different operations, as found in [IpfsConnection](https://github.com/jmdisher/Cacophony/blob/master/src/com/jeffdisher/cacophony/IpfsConnection.java).

The main concern here is that a `pin` operation could take a very long time if it is pinning a large piece of data, while it could also take a long time since the data isn't found.  In order to fast-fail the cases where the data isn't found, we typically only attempt a `pin` after successfully looking up the `size` of the data (since we typically need to check it is within limits, anyway).  While this can still fail in the pin due to the data disappearing, this at least allows for a fast-fail detection in the common case.


## Followee refresh heuristic

The logic behind how the followee data refresh is done is important and complex enough that it is fully documented within the source code so check there for both the in-depth explanation of how it works but also the physical implementation:  https://github.com/jmdisher/Cacophony/blob/master/src/com/jeffdisher/cacophony/logic/FolloweeRefreshLogic.java

**In summary**:  The algorithm caches all of the followee's meta-data but only the post attachments of a random selection of the posts they have made, favouring the most recent posts.  Further, it does this incrementally, only building the cache of meta-data, and attachment subset, over the course of multiple synchronization operations (synchronizing 5 at a time).


## Followee cache management algorithm

Similarly to the followee refresh logic, the cache logic is complex and important to the core system so it is documented in the source:  https://github.com/jmdisher/Cacophony/blob/master/src/com/jeffdisher/cacophony/logic/CacheAlgorithm.java

**In summary**:  Whenever a followee refresh is attempted, and the followee cache is too close to being full, the algorithm will randomly choose eviction victims until the cache is below its target size.


## Explicit cache

While Cacophony will automatically cache recent data from users you are following, it also needs to be able to cache locally the data requested for one-off look-ups of users and posts.  This is done using a mechanism called the `explicit cache`.

![Explicit cache for posts](img/explicit-record.jpeg)

The data cached for an explicitly loaded post (from a user not followed or from a non-cached followee post) is what one might expect:  The post meta-data, the thumbnail, and the video.  Note that the explicit cache can be asked to cache only some of this data, and later asked to find the rest (maybe only the meta-data is required for a list of unknown posts but the thumbnail and video are required to actually view it in detail).

![Explicit cache for users](img/explicit-user.jpeg)

The data cached for an explicitly loaded user (not a home user or a followee) is a bit different.  This is the data required to navigate information which describes and connects them, and a way to see their posts (in case any of these should be explicitly loaded), but not the posts, themselves:  Root, description, record list, and recommendation meta-data and their user pic.


## Generated Version.java

We want the tag name and commit hash to be shown in the WebUI so we currently generate that in this shell script:  https://github.com/jmdisher/Cacophony/blob/master/src/generate_version_file.sh

This invocation can be seen in the Ant build, here:  https://github.com/jmdisher/Cacophony/blob/9efba22f7c59034f94926d5ce504be2b3aedd42b/build.xml#L45
