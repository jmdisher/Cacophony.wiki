Version 2.x provides a long-running process with an interactive WebUI, as well as the version 1.x command-line interface.  Below is an explanation of the basic usage of this version.  It is assumed that an IPFS node is already running, locally.


### Create your Cacophony channel (2.1)

With the IPFS node running, you can now create a channel (channel creation is required even if you are just following others):

```
# Creates your Cacophony channel in the default storage directory (~/.cacophony) using the default "Cacophony" key name.
$ java -jar Cacophony.jar --createNewChannel
```

### Create your Cacophony channel (2.0)

With the IPFS node running, you can now create a channel (channel creation is required even if you are just following others):

```
# Creates your Cacophony channel in the default storage directory (~/.cacophony) using the default "Cacophony" key name.
$ java -jar Cacophony.jar --createNewChannel --ipfs /ip4/127.0.0.1/tcp/5001"
```

### Use interactive WebUI

Version 2.0 introduced an interactive WebUI which can be used to do all of what the Version 1.x commands could do, but with a GUI and as part of a long-lived process.

This means that your own user information, recommendation lists, followee lists, and video/post publication can now be done purely from the browser, once the channel is initially created.

Run this command to start the interactive server:

```
$ java -jar Cacophony.jar --run
```

This will then start a local web server you can interact with using your web browser:  http://127.0.0.1:8000

There are optional arguments to this run command:

* `--port` - Allows you to specify a port other than the default `8000`.
* `--overrideCommand` - Allows you to specify the command which should be used to process videos, when requested from the WebUI.  This command should accept the input video on `STDIN` and output the processed video on `STDOUT` (the default is `ffmpeg -i -  -c:v libvpx-vp9 -b:v 256k -filter:v fps=15 -c:a libopus -b:a 32k -f webm`).
* `--commandSelection` - Allows you to enable the command setting option in the WebUI (as this defaults to being ignored).  The default mode is `STRICT` but `DANGEROUS` can be used to enable this feature.  **WARNING**:  This is dangerous as it allows the WebUI to **request a command be run on your local system so be careful when enabling this mode!**  It is mostly just exposed for easy experimentation but **shouldn't be used in the long-term.**


### Share your public key

Other Cacophony users can follow you if you give them your public key.  This can be found on the [User Page](http://127.0.0.1:8000/user.html), and is in bold, starting with `z` (after `Public Key:`).

### Follow another user

You can look at the users you follow, and add/remove users, at the [Users you Follow page](http://127.0.0.1:8000/following.html), putting any new keys into the `Check User` field to make sure that they can be found before adding them.

### View Cacophony videos

Version 2.0 of Cacophony provides a way to read existing posts and view videos posted by yourself or the users you follow.  Your own posts can be found on your [This User page](http://127.0.0.1:8000/user.html) while you can navigate the users you follow on the [Users you Follow page](http://127.0.0.1:8000/following.html)

### Refreshing your key on the network

IPFS only stores your public key on the network for up to 24 hours.  While people can still access/cache your content without this, new users won't be able to find you.  As long as you run the Cacophony interactive server at least once every 24 hours, or leave it running, it will refresh this IPNS information for you, ensuring you can still be found.