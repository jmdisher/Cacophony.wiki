A key difference between Cacophony and most other IPFS projects is that it is **not** client-server.  That is, most IPFS projects still seem to assume that it is a database or data transfer fabric behind an otherwise traditional _server_ application where users connect as _clients_, much as they would to a traditional centralized website.

Cacophony, on the other hand, is **purely peer-to-peer**.  This means a few things:

* There is **no central server or website** users can connect to as "clients"
* There is **no central user management**, meaning each node hosts its own channel (essentially a "user") via an IPNS key
* Every participant of the network is **caching a subset of the data** which interests them (finally putting to use the massive drives most computers have which otherwise remain almost empty)
* Every participant **must be using a real computer**, as it must be able to run run the IPFS node software (meaning phones, tablets, and other electronics with restricted software environments cannot directly participate)
* There is **no central user registry** for search and discovery.  User keys must be found via other means or discovered through references within the data model (this is similar to the early internet where search engines and link exchanges were used to facilitate discovery)
* There is **no central authority** deciding what content is allowed/restricted on the system
* There is **no notion of "spam" or "user blocking/moderation"** as you only see the user content you are choosing to follow (this can be considered exclusively a white-list, not a collection of black-lists)

While this creates great flexibility and is fully self-managing, it **does create a few difficulties** which must be kept in mind:

* In order to keep your data available, you will likely need to **always leave your IPFS node running** (although this is less of a concern if you have many followers replicating your data)
* The IPNS signatures only live for roughly 24 hours (potentially far less), so new users will only be able to discover you and your content if **you have run Cacophony within that time period** (as it will automatically run this refresh - it is also very low overhead, to make this easy)
* User **interaction is currently very limited** (but there are plans to change that in [future data model revisions](https://github.com/jmdisher/Cacophony/discussions/3))

Of note, most of these problems are similar to problems we had in general internet usage in the 1990s, and we have various techniques to address those (like the aforementioned _search engines_ and _link exchanges_).