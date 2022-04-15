This page describes the on-IPFS data model.

This diagram shows an example of the layout of data for a typical small channel:

[![High-level data model diagram](img/high-level-data.jpg)](svg/high-level-data.svg)

In this diagram, you can see the XML meta-data elements in blue, which make up the core of the data model.

The corresponding XSD files for these data elements can be found in the source:

* [Index](https://github.com/jmdisher/Cacophony/blob/master/xsd/global/index.xsd)
* [Description](https://github.com/jmdisher/Cacophony/blob/master/xsd/global/description.xsd)
* [Recommendations](https://github.com/jmdisher/Cacophony/blob/master/xsd/global/recommendations.xsd)
* [Stream](https://github.com/jmdisher/Cacophony/blob/master/xsd/global/records.xsd)
* [Element](https://github.com/jmdisher/Cacophony/blob/master/xsd/global/record.xsd)

Each of the boxes shown maps directly to a single IPFS CID.  This has the consequence of meaning that this tree structure demonstrates the properties of a [Merkle Tree](https://en.wikipedia.org/wiki/Merkle_tree).  Since any modification to the data model will result in a new index node, with a new CID, the update needs to be published to IPNS with the public key of the channel.  Those following the channel are following it by this public key, meaning they can poll for updates to know when the root node for a channel has changed.

## Index

This is the root data element for every channel and there is always precisely 1 active index.  It refers directly to the **description**, **recommendations**, and **stream** by CID.

It is the index node CID which is signed and published to IPNS when a change is made on Cacophony, thus allowing followers to see the new updates by polling for changes on this public key.

This element is very small and of effectively constant size.

## Description

This is a simple sort of _user profile_ data element.  Most of its data is stored inline but the user pic image is stored out-of-line, and referenced by CID.

This data element is typically not very large.

## Recommendations

This is just a list of other channel public keys.  This allows for inter-channel discovery by channels recommending other channels which the author believes are related or at least interesting.

This data element is typically relatively small but is a linear size on the number of recommended channels.  In order to minimize needless changes on large elements, new entries should be added at the end of the list.

## Stream

The stream is a list of all the elements published to the channel, listed by CID.

This data element can easily become quite large as it contains an entry for every post made to the channel, even though this is just the CID.  In order to minimize needless changes on large elements, new entries should be added at the end of the list.

# Element

The element is a single leaf node in the meta-data structure, describing a single post to the stream.  It includes some inline meta-data, such as name and description, but also references out-of-line data elements, by CID.  These extra elements are the video files (as there could be multiple, for different resolutions/codecs), the thumnail image type (a special type), and other arbitrary file attachments.