One of the problems with systems where each user completely controls their own data is that there is no natural way to build a back-and-forth discussion concept since each data stream only includes content from a single user.

However, a basic mechanism to allow discussions to become an _emergent_ property of the total data within the network was introduced in Version 2 of the on-IPFS Cacophony data model.  This page describes the reasoning behind and implications of this approach.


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
