Some notes related to decisions made in the Cacophony implementation.

Note that this project is intended as a test-bed for not only decentralized networks and IPFS, but also other data management and software design ideas.  As a result, the decisions made won't always seem to be the most obvious answers (the _scenic route_ is sometimes taken, instead of a straight line).


## On-IPFS versus local data

The Cacophony local data model seeks to avoid duplication, wherever possible.  As a result, any information which is known to exist on the local IPFS node is NOT stored in the local data model.  This is done to keep data small (avoid duplicating the large leaf data elements) but also to avoid needing to rationalize redundant views of the same data (a problem which can happen in a duplication system but has no logical rationale).

This means that the local model is very small (aside from draft storage, the rest of the system typically only stores a few kilobytes) but also has the consequence of needing to consult the local IPFS node for reading data.

Of specific note here is the data reachable from a given user's root CID:  The root is stored in the local data but everything reachable from it only exists on the IPFS node.


## Local data event stream

Within the 2.0 development cycle, most of the local data storage (everything except for draft storage) was converted from more traditional flat files into something resembling an event stream.  This was done to avoid versioning complex serialized representations (as versioning each event in the stream is trivial) and to increase the versatility of how to interpret the data.

In future, this may also be used to permit various kinds of transactional storage actions and durability, but these concerns aren't typically important for local application storage so they have not been pursued yet.

## WebSocket MVC-style events

During the later part of the 2.0 development cycle, some of the traditional-looking REST-style data polling operations in the front-end were replaced with WebSockets containing streams of changes.

While this approach likely cannot be used by traditional web front-ends (since they expect to carry many concurrent users and likely don't want the cost of the persistent socket for each of them), it does allow the front-end to be built in more the style of a traditional desktop application:  Instead of polling for data model updates, it can be directly notified when the underlying data model changes.

This gives a feel to the design which is similar to traditional model-view-controller approaches:

* Model lives in the Cacophony server (including both the source of truth but also the server's own projections) and basic model projections can exist in the front-end (minimum required to bind the UI together)
* View exists purely within the front-end, allowing for an arbitrary number of projections or clients
* Controller logic is still done via REST calls (this was attempted via WebSockets but just added complexity for no benefit as the stateful nature of the connection offered no advantages)


## On-IPFS XSD schema and generated glue

The on-IPFS data model uses XML.  This is partly due to it being language-agnostic (as opposed to JSON which contains some JavaScript _isms_), being well-supported across different environments for a long time, and having a well-defined schema definition language (XSD) which can be used to encode many of the data rules declaratively.

The schema files for version 1 of the on-IPFS data model can be found here:  https://github.com/jmdisher/Cacophony/tree/master/xsd/global

The script which is run locally to generate the glue code can be found here:  https://github.com/jmdisher/Cacophony/blob/master/src/generate_data.sh

The `GlobalData` helpers for serializing/deserializing the glue objects can be found here:  https://github.com/jmdisher/Cacophony/blob/master/src/com/jeffdisher/cacophony/data/global/GlobalData.java


## Cacophony "Commands"

Cacophony is mostly designed around the idea that high-level "Command" objects encapsulate the meaning of an operation.  This can be a data reading operation or a mutative action.  These commands can be created for different reasons and run in different contexts but they should encapsulate the high-level meaning of what is being done.

These commands are implementations of the `ICommand` interface and can mostly be found here:  https://github.com/jmdisher/Cacophony/tree/master/src/com/jeffdisher/cacophony/commands

An example of running such a command in the simple command-line mode can be found here:  https://github.com/jmdisher/Cacophony/blob/9efba22f7c59034f94926d5ce504be2b3aedd42b/src/com/jeffdisher/cacophony/Cacophony.java#L117

The [interactive server](https://github.com/jmdisher/Cacophony/blob/master/src/com/jeffdisher/cacophony/interactive/InteractiveServer.java) synthesizes these command objects for some of its operations, as well.  For example, here is a case where the REST entry-point for editing a post uses the same command as the command-line:  https://github.com/jmdisher/Cacophony/blob/9efba22f7c59034f94926d5ce504be2b3aedd42b/src/com/jeffdisher/cacophony/interactive/POST_Form_EditPost.java#L50


## IO Scheduling

The IPFS library Cacophony uses for interacting with the local node provides a simple synchronous interface over the IPFS node's API server.  As these operations are network-bound, we want to be able to run many concurrently.  In order to support this, while still exposing a largely synchronous abstraction, we use `futures` returned by the [MultiThreadedScheduler](https://github.com/jmdisher/Cacophony/blob/master/src/com/jeffdisher/cacophony/scheduler/MultiThreadedScheduler.java).

Additionally, we must consider how most of the IPFS operations fail as a timeout.  For example, trying to `pin` a CID which doesn't exist will just result in the node searching for it on the network, forever.  Note that this is the nature of the type of system that IPFS is:  Not all of the data model is in a single place so there isn't exactly a "file not found" result, more of a "you aren't looking hard enough".

Cacophony handles this case by using different timeout thresholds for different operations, as found in [IpfsConnection](https://github.com/jmdisher/Cacophony/blob/master/src/com/jeffdisher/cacophony/logic/IpfsConnection.java).

The main concern here is that a `pin` operation could take a very long time if it is pinning a large piece of data, while it could also take a long time since the data isn't found.  In order to fast-fail the cases where the data isn't found, we typically only attempt a `pin` after successfully looking up the `size` of the data (since we typically need to check it is within limits, anyway).  While this can still fail in the pin due to the data disappearing, this at least allows for a fast-fail detection in the common case.


## Followee refresh heuristic

The logic behind how the followee data refresh is done is important and complex enough that it is fully documented within the source code so check there for both the in-depth explanation of how it works but also the physical implementation:  https://github.com/jmdisher/Cacophony/blob/master/src/com/jeffdisher/cacophony/logic/FolloweeRefreshLogic.java


## Followee cache management algorithm

Similarly to the followee refresh logic, the cache logic is complex and important to the core system so it is documented in the source:  https://github.com/jmdisher/Cacophony/blob/master/src/com/jeffdisher/cacophony/logic/CacheAlgorithm.java


## Explicit cache

While Cacophony will automatically cache recent data from users you are following, it also needs to be able to cache locally the data requested for one-off look-ups of users and posts.  This is done using a mechanism called the `explicit cache`.

[![Explicit cache for posts](img/explicit-record.jpeg)](svg/explicit-record.svg)

The data cached for an explicitly loaded post (from a user not followed or from a non-cached followee post) is what one might expect:  The post meta-data, the thumbnail, and the video.

[![Explicit cache for users](img/explicit-user.jpeg)](svg/explicit-user.svg)

The data cached for an explicitly loaded user (not a home user or a followee) is a bit different.  This is the data required to navigate information which describes and connects them, but not what they have posted:  Root, description, and recommendation meta-data and their user pic.


## Generated Version.java

We want the tag name and commit hash to be shown in the WebUI so we currently generate that in this shell script:  https://github.com/jmdisher/Cacophony/blob/master/src/generate_version_file.sh

This invocation can be seen in the Ant build, here:  https://github.com/jmdisher/Cacophony/blob/9efba22f7c59034f94926d5ce504be2b3aedd42b/build.xml#L45
