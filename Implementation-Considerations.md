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
* Controller logic is still largely done via REST calls but sometimes uses WebSocket messages (still not sure which approach makes the most sense)