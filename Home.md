Cacophony is an experimental video sharing and blogging system, built on top of IPFS.  Essentially, it can be thought of as a sort of "decentralized YouTube".

### What does decentralized mean?

The main idea behind being _decentralized_ is that there is no single _central_ web site or user database for the system.  Every user controls their own content, defines themselves as a user, hosts their own content, and hosts some of the content of other users they are following.

See [Defining Decentralization](https://github.com/jmdisher/Cacophony/wiki/Defining-Decentralization) for a more in-depth discussion of this matter (including how this differs against things like programmable blockchains).


### What's the catch?

If this sounds too good to be true, keep in mind that this design has some limiting implications.

First off, **you are hosting your own content**.  This means that you need to run the IPFS node on a real computer (not a phone or tablet) which is actively connected to the internet.  If you have few followers, you will be shouldering almost all of the burden of uploading data to them.  The more followers you have, the more of that burden which will be shared around the network.  To give you a basic sense of this, if you have 1 follower, you will need to upload all of your data to them, but if you have millions of followers, you probably only need to upload your data to a few hundred of them.

Secondly, there is **no direct way to search for other users**.  There is no central user database so there is no single entity which knows who is participating.  Users can _recommend_ each other to their own followers, but there is no explicit way to search for what content is out there.

Thirdly, **replies you post** to other users' content will only be seen by them if they are following you.  Since you publish your own data, there is no way for someone else to add content to that data stream.  In the cases where a more public discussion is needed, where not everyone already knows and follows each other, it is possible to provide a URL with a post you make where a discussion may be happening.  That said, the upside to this limitation is that there is **no spam on the system** since you only see the data from users you are following.

Fourthly, the **network won't remember you forever**.  When you post a new update, Cacophony publishes this change to the IPFS naming system (IPNS) so that your followers can see that something changed.  This naming system will forget these updates, in order to save space, over time.  This means that new followers will no longer be able to find your data roughly 24 hours after your last post.  Cacophony offers a `--republish` option specifically for this reason:  It allows you to refresh this IPNS entry.  Note that this **republication is done automatically** if running Cacophony as an interactive server.