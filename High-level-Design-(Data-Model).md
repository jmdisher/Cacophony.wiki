This page describes the on-IPFS data model.

This diagram shows an example of the layout of data for a typical small channel:

![High-level data model diagram](img/data-model.jpeg)

In this diagram, you can see the XML meta-data elements in blue, which make up the core of the data model.

The corresponding XSD files for these data elements can be found in the source:

* [CacophonyRoot](https://github.com/jmdisher/Cacophony/blob/master/xsd/root2.xsd)
* [CacophonyDescription](https://github.com/jmdisher/Cacophony/blob/master/xsd/description2.xsd)
* [CacophonyRecommendations](https://github.com/jmdisher/Cacophony/blob/master/xsd/recommendations2.xsd)
* [CacophonyRecords](https://github.com/jmdisher/Cacophony/blob/master/xsd/records2.xsd)
* [CacophonyRecord](https://github.com/jmdisher/Cacophony/blob/master/xsd/record2.xsd)
* [CacophonyExtensionVideo](https://github.com/jmdisher/Cacophony/blob/master/xsd/extensions2_video.xsd)

The previously-used _version 1_ of these files (still read but not written by version 4.0 or later):

* [Index](https://github.com/jmdisher/Cacophony/blob/master/xsd/global/index.xsd)
* [Description](https://github.com/jmdisher/Cacophony/blob/master/xsd/global/description.xsd)
* [Recommendations](https://github.com/jmdisher/Cacophony/blob/master/xsd/global/recommendations.xsd)
* [Stream](https://github.com/jmdisher/Cacophony/blob/master/xsd/global/records.xsd)
* [Element](https://github.com/jmdisher/Cacophony/blob/master/xsd/global/record.xsd)

Each of the boxes shown maps directly to a single IPFS CID.  This has the consequence of meaning that this tree structure demonstrates the properties of a [Merkle Tree](https://en.wikipedia.org/wiki/Merkle_tree).  Since any modification to the data model will result in a new root node, with a new CID, the update needs to be published to IPNS with the public key of the channel.  Those following the channel are following it by this public key, meaning they can poll for updates to know when the root node for a channel has changed.

## CacophonyRoot

This is the root data element for every channel and there is always precisely 1 active root element for a given channel.  It refers directly to the `cacophony.description`, `cacophony.recommendations`, and `cacophony.records` data elements by CID.

It is **the root node CID which is signed and published to IPNS** when a change is made on Cacophony, thus allowing followers to see the new updates by polling for changes on this public key.

It is worth noting that this element changes every time there is a modification to any other element in the tree (as it is the root node in the Merkle Tree).  When a new version is created and published, it is considered the **active root element of the channel** and the previous versions are considered defunct.  Note that defunct versions typically still exist on the network, as those belong to followees, but the active version will eventually be adopted as they see that it was published.

This element cannot be larger than `16 KiB`:  https://github.com/jmdisher/Cacophony/blob/a96c9748e51c64453835f5ce30221bf3781be44c/src/com/jeffdisher/cacophony/utils/SizeLimits2.java#L17C30-L17C30


## CacophonyDescription

This is a simple sort of _user profile_ data element.  Most of its data is stored inline but the user pic image is stored out-of-line, and referenced by CID.

This element cannot be larger than `64 KiB`:  https://github.com/jmdisher/Cacophony/blob/a96c9748e51c64453835f5ce30221bf3781be44c/src/com/jeffdisher/cacophony/utils/SizeLimits2.java#L24

Further, if there is an attached image for the user, it cannot be larger than `2 MiB`:  https://github.com/jmdisher/Cacophony/blob/a96c9748e51c64453835f5ce30221bf3781be44c/src/com/jeffdisher/cacophony/utils/SizeLimits2.java#L30


## CacophonyRecommendations

This is just a list of other channel public keys.  This allows for inter-channel discovery by channels recommending other channels which the author believes are related or at least interesting.

This data element is typically relatively small but is a linear size on the number of recommended channels.  In order to minimize needless changes on large elements, new entries should be added at the end of the list.

This element cannot be larger than `128 KiB`:  https://github.com/jmdisher/Cacophony/blob/a96c9748e51c64453835f5ce30221bf3781be44c/src/com/jeffdisher/cacophony/utils/SizeLimits2.java#L36


## CacophonyRecords

This is a list of all of the `CacophonyRecord` elements published to the channel, listed by CID.

This data element can easily become quite large as it contains an entry for every post made to the channel, even though this is just the CID.  In order to minimize needless changes on large elements, new entries should be added at the end of the list.

This element cannot be larger than `1 MiB`:  https://github.com/jmdisher/Cacophony/blob/a96c9748e51c64453835f5ce30221bf3781be44c/src/com/jeffdisher/cacophony/utils/SizeLimits2.java#L43


## CacophonyRecord

This is a single leaf node in the meta-data structure, describing a single post to the stream.  It includes some inline meta-data, such as name and description, but also references an out-of-line `thumbnail` image, by CID.

Of special note, there is also an inline `extension` element which can be used to attach other information or meaning to a single record, based on the type given.

This element cannot be larger than `128 KiB`:  https://github.com/jmdisher/Cacophony/blob/a96c9748e51c64453835f5ce30221bf3781be44c/src/com/jeffdisher/cacophony/utils/SizeLimits2.java#L50


## CacophonyExtensionVideo

The only currentlly-defined `extension` type, as of version 4.0.  This allows for extra video files to be attached to the record.  These files can be of different resolutions/codecs, or may be audio only.

This element is stored inline in `CacophonyRecord` so it doesn't have an independent size limit.


# Multi-version Considerations

Now that there are 2 versions of the Cacophony on-IPFS data model, there is a rule for how they can interact (since many v2 streams still contain v1 posts):  A v1 meta-data element can only reference a v1 meta-data element but v2 can reference either v1 or v2.


# ReplyTo Considerations

One of the problems with systems where each user completely controls their own data is that there is no natural way to build a back-and-forth discussion concept since each data stream only includes content from a single user.

However, a basic mechanism to allow discussions to become an _emergent_ property of the total data within the network was introduced in Version 2 of the on-IPFS Cacophony data model:  The optional `replyTo` tag in the `CacophonyRecord`.


## Considering real-world conversations

In a broader sense, this problem already exists in the real world:  A conversation between 2 people is already composed of 2 people speaking a set of lines, independently.  In that instance, responding to someone doesn't put your words in their mouth nor does it make rebroadcasting your response their responsibility.  Here, the idea of a "discussion" is already an emergent property as it is a synthetic structure inferred by both parties or a third-party who is listening to both.

A situation where this may seem more obvious is when listening to someone on the phone:  It doesn't sound like a rational discussion when you only hear one side.

These ideas and limitations have direct analogues in the Cacophony data model.


## Speaking or responding in Cacophony

The `replyTo` field was added as an optional field in a `CacophonyRecord` in Version 2 of the data model (supported in version 3.1 and created in version 4.0).

While most posts made do not include this field, one can add it as a reference to another `CacophonyRecord` (by CID).

This kind of _back-pointer_ allows for tooling to infer what the conversational context of both posts would be, with arbitrary complexity.  That is, any length of conversation and any number of participants, so long as each is only responding to a single post (as the number of posts responding to you is unbounded and not part of your data).

Additionally, it introduces a new form of user discovery since a third-party may only see the reply through the users they are following and could discover the original speaker through this back-pointer.  This allows for an organic clustering of users related through interests and discussions, much like how real-world social bonds are formed (not having a machine select candidates).


## Illustrating emergent discussions

![2 user streams, when communicating](img/reply-split.jpeg)

In this example, 2 users are shown, each with their own stream of posts.  They each fully own their own data and the relationship between the elements is a soft relationship which is only hinted at via the _reply_ fields.

![emergent discussion](img/reply-combined.jpeg)

Here we see exactly the same data using the back-pointers described by the reply fields to render the actual discussion thread.

This can easily be rendered this way by software, allowing the emergent discussion structure to become the actual user experience.


## How does this deal with spam?

Note that a user can still technically only see their own posts and the posts of those they are following.

This means that _spam_ (unsolicited contact from an unknown user) would never be visible to the original user.  If someone replies to you, you only _hear_ it if you are _listening_ to them.  Otherwise, they are effectively talking to themselves.

Hence, this conventional kind of spam does not occur.

