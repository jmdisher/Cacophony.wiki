Cacophony is an experimental video sharing system, built on top of IPFS.  Essentially, it can be thought of as a sort of "decentralized YouTube".

### What does decentralized mean?

The main idea behind being _decentralized_ is that there is no single _central_ web site or user database for the system.  Every user controls their own content, defines themselves as a user, hosts their own content, and hosts some of the content of other users they are following.

### So, like a blockchain?

Not really.  A blockchain is decentralized in that every node in the network has _all the data_ which exists on the network, where no single node is "special" of "blessed" (assuming we are talking about public blockchains).  This is part of why blockchains are so slow and expensive to operate.

They are a great way to solve problems like payments, so long as privacy isn't required, since it means everyone has the data and agrees on what it means.  They are a poor fit for general data storage or applications since every new data element is a cost to all existing participants.

Cacophony is built on top of IPFS, which is a _distributed hash table_.  This is different in that not every node contains all data.  Instead, they just know how to ask the network _who has the data_ they are looking for.  If multiple nodes on the network have the data, they will be able to pull it from a close node or multiple nodes.  The overhead of running a node isn't caching all the data, but perhaps caching part of this directory.

This means that new nodes added to the system don't immediately take on overhead of the network's history (whereas a blockchain node does) and a new user publishing content has minimal impact on the rest of the network (just telling the network it is offering some data).

As a result, the system scales far more effectively.

### Oh, so is it more like BitTorrent

Actually, yes.  IPFS works much like BitTorrent, where you don't need to distribute a new torrent file for each piece of data you are sharing.  Instead, you just share the _hash_ of the data you stored on your node and the network will be able to pull it from you.

### What's the catch?

If this sounds too good to be true, keep in mind that this design has some limiting implications.

First off, you are hosting your own content.  This means that you need to run the IPFS node on a real computer (not a phone or tablet) which is actively connected to the internet.  If you have few followers, you will be shouldering almost all of the burden of uploading data to them.  The more followers you have, the more of that burden which will be shared around the network.  To give you a basic sense of this, if you have 1 follower, you will need to upload all of your data to them, but if you have millions of followers, you probably only need to upload your data to a few hundred of them.

Secondly, there is no direct way to search for other users.  There is no central user database so there is no single entity which knows who is participating.  Users can _recommend_ each other to their own followers, but there is no explicit way to search for what content is out there.

Thirdly, there is no direct way to respond to posted content.  Since you publish your own data, there is no way for someone else to add content to that data stream.  While it is possible to provide a URL, along with a post, where a discussion may be happening, there is no built-in mechanism to facilitate a discussion or feedback.  Note that [the "respondingTo" proposal](https://github.com/jmdisher/Cacophony/discussions/3) may provide a way to partially address this case.  That said, the upside to this limitation is that there is no spam on the system since you only see the data from users you are following.

Fourthly, the network won't remember you forever.  When you post a new update, Cacophony publishes this change to the IPFS naming system (IPNS) so that your followers can see that something changed.  This naming system will forget these updates, in order to save space, over time.  This means that new followers will no longer be able to find your data roughly 24 hours after your last post.  Cacophony offers a `--republish` option specifically for this reason:  It allows you to refresh this IPNS entry.  Note that this republication is done automatically if running Cacophony as an interactive server.