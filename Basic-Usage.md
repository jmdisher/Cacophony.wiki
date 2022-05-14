
Basic usage will be printed when starting the program with no arguments (`java -jar Cacophony.jar`).

Common usage pattern is shown below.  These commands assume that any required `IPFS_PATH` variable has been set and that the `ipfs` binary is on your `PATH`.

Cacophony needs an IPFS key so it can publish your updates.  By default, it will use a key named `Cacophony` (attempting to create it, if not found).  If you wish to override this so it will use a different key name, pass that in via the `CACOPHONY_KEY_NAME` environment variable when running the `--createNewChannel` command.

Note that, by default, Cacophony will store its own index data in the directory `~/.cacophony`, but this can be overridden by setting the `CACOPHONY_STORAGE` environment variable to point to the desired location.

### Starting IPFS

Cacophony depends on access to an IPFS node's API gateway so start it up (this assumes default configuration):

```
# Initialize your IPFS repository (skip this if you already did this).
$ ipfs init

# Start the IPFS daemon in the background.
$ ipfs daemon &
```

### Create your Cacophony channel

With the IPFS node running and your key created, you can now create a channel (channel creation is required even if you are just following others):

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

Further examples of usage can be found in the `integration_test/scripts/` directory.
