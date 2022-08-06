Version 1.x uses simple single-action command-line invocations with no long-running or interactive process.  Below is an explanation of the basic usage of this version.  It is assumed that an IPFS node is already running, locally.


### Create your Cacophony channel

With the IPFS node running, you can now create a channel (channel creation is required even if you are just following others):

```
# Creates your Cacophony channel in the default storage directory (~/.cacophony) using the default "Cacophony" key name.
$ java -jar Cacophony.jar --createNewChannel --ipfs /ip4/127.0.0.1/tcp/5001"
```

### Set channel description

You can now set the name, description, and/or user picture using this command (you can leave out any you don't want to change):

```
$ java -jar Cacophony.jar --updateDescription --name "Your channel name" --description "A longer description of your channel" --pictureFile "/path/to/a/JPEG/user/pic.jpg"
```

### Post a video

Posting a video will update your channel so anyone following you can refresh and see it:

```
$ java -jar Cacophony.jar --publishSingleVideo --name "Post name" --description "Longer post description" --thumbnailJpeg "/path/to/JPEG/thumbnail.jpg" --videoFile "/path/to/video/file.webm" --videoMime "video/webm" --videoHeight 480 --videoWidth 640
```

### Share your public key

Other Cacophony users can follow you if you give them your public key:

```
$ java -jar Cacophony.jar --getPublicKey
```

You can then give them this key or post it publicly for anyone to use (the can only use this to find your videos, not impersonate you, or anything).

### Follow another user

You can follow another user, if given their public key:

```
$ java -jar Cacophony.jar --startFollowing --publicKey "public key from user"
```

### View Cacophony videos

Version 1.0 of Cacophony does not provide an interactive way to view/post videos (as it is mostly just a tech demo) but you can ask it to output everything it has into a static website for you:

```
$ java -jar Cacophony.jar --htmlOutput --directory "/path/to/output/directory"
```

It will then give you a link you can open in your browser to view the videos posted by you or anyone you are following.

### Refreshing your key on the network

IPFS only stores your public key on the network for up to 24 hours.  While people can still access/cache your content without this, new users won't be able to find you.  This means **you need to run this command once every 24 hours for new followers to be able to find you** (happens automatically when you update your description or post a new video):

```
$ java -jar Cacophony.jar --republish
```
