Cacophony is an experimental video sharing and blogging system, built on top of IPFS.  Essentially, it can be thought of as a sort of "decentralized YouTube".


### What is IPFS?

IPFS stands for "InterPlanetary File System" and it provides a way to store and access key-value data (essentially a file name and contents) across a peer-to-peer network, instead of using a centralized data storage host.

More information on IPFS can be found here:  [https://ipfs.tech/](https://ipfs.tech/).

To touch on the most **basic usage**:  If users A and B are both running IPFS nodes on their systems and user A uploads a file, their node will give them a name for that file (technically a _hash_).  User B can then ask their node for the file with that name and they will receive a copy without any special central server.  They have this capability just by both running the software and being attached to the internet.


### What does decentralized mean?

The main idea behind being _decentralized_ is that there is no single _central_ web site or user database for the system.  Every user controls their own content, defines themselves as a user, hosts their own content, and hosts some of the content of other users they are following.

See [Defining Decentralization](https://github.com/jmdisher/Cacophony/wiki/Defining-Decentralization) for a more in-depth discussion of this matter (including how this differs against things like programmable blockchains).


### What's the catch?

If this sounds too good to be true, keep in mind that this design has some limiting implications.

First off, **you are hosting your own content**.  This means that you need to run the IPFS node on a real computer (not a phone or tablet) which is actively connected to the internet.  If you have few followers, you will be shouldering almost all of the burden of uploading data to them.  The more followers you have, the more of that burden which will be shared around the network.  To give you a basic sense of this, if you have 1 follower, you will need to upload all of your data to them, but if you have millions of followers, you probably only need to upload your data to a few hundred of them.

Secondly, there is **no direct way to search for other users**.  There is no central user database so there is no single entity which knows who is participating.  Users can _recommend_ each other to their own followers, and they can discover other users through those followers by seeing what they reply to, but there is no explicit way to search for what content is out there or who is producing content.  It is more like E-Mail, in that sense.

Thirdly, **replies you post** to other users' content will only be seen by them if they are following you.  Since you publish your own data, there is no way for someone else to add content to that data stream.  In the cases where a more public discussion is needed, where not everyone already knows and follows each other, it is possible to provide a URL with a post you make where a discussion may be happening.  That said, the upside to this limitation is that there is **no spam on the system** since you only see the data from users you are following.

Fourthly, the **network won't remember you forever**.  When you post a new update, Cacophony publishes this change to the IPFS naming system (IPNS) so that your followers can see that something changed.  This naming system will forget these updates, in order to save space, over time.  This means that new followers will no longer be able to find your data roughly 24 hours after your last post.  Cacophony offers a `--republish` option specifically for this reason:  It allows you to refresh this IPNS entry.  Note that this **republication is done automatically** if running Cacophony as an interactive server.


## Project goals

To keep this project from growing unbounded in scope or allowing misleading assumptions around future plans, there is a specific list of goals which are in scope and a clarifying list of features which are explicitly not in scope.


### Goals within scope

These are the goals which were considered within scope to solve within the Cacophony experiment:

* share video/audio/blog content without central storage location
* have some solution to different resolutions
* consume content from other users without central user database
* share content to other users such that the bandwidth cost scales sub-linearly relative to consumer count
* allow posts to _reply_ to other posts, such that discussions can emerge


### Out of scope

These concerns are considered out of scope for Cacophony (at least so far):

* user search
  * there is no central user database so nowhere to "search"
  * this more-closely resembles the open internet where some kind of search engine may be useful
  * users can _recommend_ a channel, which allows for a rudimentary user web
  * users can _reply_ to other posts, which allows those seeing their post to discover the parent post and its user
* content search
  * there is no central storage location so nowhere to "search"
  * this more-closely resembles the open internet where some kind of search engine may be useful
* feedback/discussion capability
  * the content is owned by the user and is stored as immutable on IPFS so other users can't write to it
  * users can create posts which _reply_ to other posts.  This kind of meta-data allows for the rendering of post relationships, such that discussion threads become an emergent property
* access restriction
  * the assumption is that this is only intended for sharing public content
  * as their is no central data owner, access restrictions would require a sort of data element encryption, which is out of scope
* mobile phones and tablets
  * both IPFS and Cacophony assume that they are running on a full computer.  While modern smart phones easily could run these systems from a hardware perspective, the vendors of these devices have locked them down to the point where this isn't an option
  * this would likely require a centralized gateway to be constructed


## How does it work?

Fundamentally, Cacophony stores 2 kinds of information:

1. "Leaf" data files:  These are the actual videos, audio clips, or images being shared and represent the bulk of the data in the system.
1. "Meta-data" XML files:  These files are small, describing the user and the list of videos they have posted.  They are used to find the leaf files and their descriptions.

All the meta-data and leaf files are reachable from the top-level meta-data "root", which is signed by the user's **private key**.  The corresponding **public key** is also how the users are identified, since there is no centralized user management.  See the [appendix for public-private keys](https://github.com/jmdisher/Cacophony/wiki#public-private-keys) for an explanation of what this means.

![Basic sketch of user meta-data](img/data-model.jpeg)


### How does a follower get the data?

The start of the process is that a follower **resolves the user's public key**.  This will give them the name of the most recent meta-data root file published by the user.

From this point, the follower requests a copy of **all of the meta-data**.  Then, it selects a **subset of the user's posts** and requests a copy of the leaf data elements connected to it.

Periodically, Cacophony checks to see if the meta-data root for the user has changed (which happens every time the user posts something).  If so, it will copy the new meta-data, release the old copies, and select a subset of the posts added to copy (meaning it will request the associated leaf files).  The approach it uses to select the posts will favour the most recent ones (since those are usually of more interest).


### Where is the data stored and where does it come from?

**Every Cacophony user is running a copy of IPFS locally**.  The data they have posted or the data they have copied as a follower is **stored on their machine** in a location managed by the IPFS software.

When a follower requests a copy of this data, **any node which has a copy can respond**.  This means the original author or any of their followers.  As a result, following a user does quite literally _support_ their content as it allows the follower to shoulder some of their bandwidth burden.

Additionally, since copies of the data can be found on so many different nodes, it means that any one of them (even the author) being offline doesn't mean that the data is inaccessible.  **The more followers they have, the more redundant copies exist across the internet**.

![Data distributed across followers on the network](img/distributed-replication.jpg)


### How does this differ from centralized models?

This purely peer-to-peer approach is very different from how centralized websites work, from the outside, but oddly similar to how they work, on the inside.  In effect, **Cacophony allows that model to be turned inside out**.

In a centralized model, a client requests a resource from a central website but this is really just a gateway into that organization's stored data.  For locality-based performance, but also redundancy and availability reasons, the organization already stores multiple copies of their data around the world.

In a sense, Cacophony resembles how such a system would work if the centralized gateways did not exist and the data replicas were stored on the clients.  This is consistent with the general peer-to-peer philosophy where **all participants are simultaneously servers and clients**.


## How do I get started?

Take a look at the [Getting Started](/jmdisher/Cacophony/wiki/Getting-Started) page to see detailed instructions around how to start using the system.


## What about bad actors?

See detailed document around [Bad Actors](https://github.com/jmdisher/Cacophony/wiki/Bad-Actors).


## Scalability concerns

See detailed document around [Scalability Concerns](https://github.com/jmdisher/Cacophony/wiki/Scalability-Concerns).


## Current limitations and future plans

Cacophony is, at its heart, an experiment and attempt to bolster conversation around **fully peer-to-peer decentralized applications**.  As such, it is more of an evolving tech demo than a traditional user product.  This means that there are ideas for the future to increase both usability but also efficiency and capability.


### Discoverability

Currently, **finding other users on the system is difficult**.  Aside from finding their public key in some other location, where you already know them, finding users isn't obvious (as their is no central user database).  However, Cacophony does provide some ways to discover other users:

* users can find each other is via the users recommended by users they are already following
* users can read the parent post to which one of the users they already follow is replying to and discover the author ([more information around replies and discussion threads](https://github.com/jmdisher/Cacophony/wiki/ReplyTo-Considerations))

![User C can see B via recommendation, but that is all](img/follow-recommend.jpg)


##  Appendix

### Public-private Keys

This document refers to **public keys** and **private keys**.  While this is a complicated topic, only a basic understanding is required to know how they are used by IPFS and Cacophony.

These keys are **produced as a pair**, and are used with **cryptographic signatures**.  These signatures are small pieces of data **created** by applying the **private key** to a piece of data you want to sign.  Anyone with the **public key** can use it to **validate** that the signature was applied by the corresponding private key **without** being able to produce the signature, itself, or have any knowledge of the private key.

This usage is common when the creator of a piece of data wants to **prove to others that the data hasn't changed** since they created it:  Someone trying to forge the data wouldn't be able to forge the signature.

**Cacophony users** request that IPFS **sign their data** using the private key and their **followers can then look this up and validate it using the public key**.  This is why users are identified by their public keys.

