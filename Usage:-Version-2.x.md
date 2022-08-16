Version 2.x provides a long-running process with an interactive WebUI, as well as the version 1.x command-line interface.  Below is an explanation of the basic usage of this version.  It is assumed that an IPFS node is already running, locally.

**NOTE:**  This version is currently under active development so this page will change as time goes on.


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

### Use interactive WebUI to post video

Version 2 introduced the ability to use the web browser's access to your web cam in order to capture a video directly, request post-processing compression from the browser (if you have tools installed locally), and composing drafts to publish directly from the browser.

Run this command to start the interactive server for building and publishing these drafts:

```
$ java -jar Cacophony.jar --run
```

This will then start a local web server you can interact with using your web browser:  http://127.0.0.1:8000

There are optional arguments to this run command:

* `--overrideCommand` - Allows you to specify the command which should be used to process videos, when requested from the WebUI.  This command should accept the input video on stdin and output the processed video on stdout (the default is `ffmpeg -i -  -c:v libvpx-vp9 -b:v 256k -filter:v fps=15 -c:a libopus -b:a 32k -f webm`).
* `--commandSelection` - Allows you to enable the command setting option in the WebUI (as this defaults to being ignored, as of `2.0-pre1`).  The default mode is `STRICT` but `DANGEROUS` can be used to enable this feature.  WARNING:  This is dangerous as it allows the WebUI to request a command be run on your local system so be careful when enabling this mode!  It is mostly just exposed for easy experimentation but shouldn't be used in the long-term.

**NOTE:**  This user interface will be explained in greater detail as it solidifies over the course of 2.x development.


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

Version 2.x of Cacophony does not yet provide an interactive way to update the video cache or navigate it so the mechanism from 1.x must still be used, at the moment (this will change in the 2.x development time frame).  This means generating a static website:

```
$ java -jar Cacophony.jar --htmlOutput --directory "/path/to/output/directory"
```

It will then give you a link you can open in your browser to view the videos posted by you or anyone you are following.

### Refreshing your key on the network

IPFS only stores your public key on the network for up to 24 hours.  While people can still access/cache your content without this, new users won't be able to find you.  This means **you need to run this command once every 24 hours for new followers to be able to find you** (happens automatically when you update your description or post a new video):

```
$ java -jar Cacophony.jar --republish
```
