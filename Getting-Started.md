### Get IPFS and Cacophony

In order to use Cacophony, you will need to run an [IPFS node](https://ipfs.io/) on your local machine.  Either the command-line or desktop node software will be required:

* [command-line kubo server](https://dist.ipfs.io/#go-ipfs)
* [IPFS desktop application](https://docs.ipfs.tech/install/ipfs-desktop/)

Download the [latest Cacophony release](https://github.com/jmdisher/Cacophony/releases) and unzip it.

Note that Cacophony requires **Java 16** or later.

### Start IPFS

If using the desktop client, you should just need to double-click it.  If using the command-line client, you will need to initialize the storage, first:

```
$ ipfs init
$ ipfs daemon
```

In order to use Cacophony, you will need one of these running (for others to discover your content, IPFS will still need to run, even thought Cacophony only needs to run once every 24 hours).

### Start Cacophony

From the directory where you unzipped Cacophony, you will need to run this command:

```
java -Xmx32m -jar Cacophony.jar --run
```

This will start the interactive Cacophony server and you can begin using it:  http://127.0.0.1:8000/

An easy way to start viewing content is to follow the demo channel:  http://127.0.0.1:8000/following.html?queryKey=z5AanNVJCxnJ6qSdFeWsMDaivGJPPCVx8jiopn9jK7aUThhuQjhERku

# Older versions (pre-3.0)

### Start IPFS (command-line)

Once that is installed or on your `PATH` (or just use the absolute path in these instructions), you will need to init the IPFS storage repository and then start it in daemon mode so that Cacophony can use it.

```
$ ipfs init
$ ipfs daemon
```

It should print a line which looks like `API server listening on /ip4/127.0.0.1/tcp/5001`.  This will be important later (note that 2.1 doesn't require specifying this, if it is this default value).

Note that you need to leave the IPFS daemon running in order to use Cacophony.

### Start IPFS (desktop application)

If using the desktop application, just start it as you would any other application on your platform.

Note that you need to leave the IPFS daemon running in order to use Cacophony.

### Cacophony 2.1 Quickstart

The easiest way to get up and running with Cacophony is to use the quickstart mode with all default options (since defaults are correct for most users).

In the directory where you unzipped the Cacophony release, test that it will run correctly with `java -jar Cacophony.jar`.  This should output its options.  Now, you are ready to create the channel.

This command will create a new channel with name "Quick user" (but that is just a demonstration - anything would work there) and will start following the demo channel:

```
java -jar Cacophony.jar --quickstart --name "Quick user"
```

After that has run, you can start the interactive server and it will start synchronizing the demo channel's content:

```
java -jar Cacophony.jar --run
```

This will print `Cacophony interactive server running: http://127.0.0.1:8000`.  You can now open this in your browser:  [http://127.0.0.1:8000](http://127.0.0.1:8000).

After stopping the server, you can re-start it by re-running the `--run` command, as the channel now already exists.

You are now connected to the Cacophony network!


### Cacophony 2.1 Detailed Options

It it possible to create a channel without setting the name or following the default channel:

```
java -jar Cacophony.jar --createNewChannel
```

From here, the `--run` can be used, as above.

If the IPFS API server is listening on a port other than 5001, then set this environment variable to where it is listening:  `CACOPHONY_IPFS_CONNECT="/ip4/127.0.0.1/tcp/5001"`

Cacophony stores information describing the local channel in `~/.cacophony`, by default (note that this is _tiny_ - the actual data storage is managed by IPFS so look at its config to see where it is putting data).  If you want to change this, set this environment variable to the directory you want to use: `CACOPHONY_STORAGE="/path/to/storage"`.

NOTE:  If any of these environment variable overrides are used, they must be used for **ALL commands** (best use a shell script or set these in your shell environment).


### Publishing a post

Once the interactive server is running, you can access the web interface to publish a new post:  [http://127.0.0.1:8000/publish.html](http://127.0.0.1:8000/publish.html).

From here, you can choose whether or not the post should be just text and a thumbnail (optional), include a video attachment or an audio attachment.  While the thumbnail, video, or audio can be uploaded directly from your computer (assuming you created them using dedicated editing software, for example), it is also possible to use your web cam to directly capture these from within your browser.

NOTE:  Browsers typically create very large video files, as compared to actual video editors (often ~8x the size for the same quality).  Given that you want to **make the files you host as small as possible**, to encourage more followers to keep replicas of more of your files, this generally means that it will make more sense to **use dedicated editor software** when posting a video.  If, however, you have `ffmpeg` installed on your system, Cacophony does provide a processing capability within the browser.  In those cases, change the video bitrate from `256000` to `2500000` and use this processing option to dramatically shrink the file before publishing.  Audio-only posts are generally fine capturing directly from the browser.


# Previous version documentation (pre-2.1)

While these commands generally work in version 2.1, they not commonly used.

### Cacophony 2.0 Channel Creation

In the directory where you unzipped the Cacophony release, test that it will run correctly with `java -jar Cacophony.jar`.  This should output its options.  Now, you are ready to create the channel.

```
java -jar Cacophony.jar --createNewChannel --ipfs /ip4/127.0.0.1/tcp/5001
```

(Note the `/ip4/127.0.0.1/tcp/5001` from above - it may be different for you but this is the default)

If you see `Initial state published to Cacophony!`, then your channel is created.

## Version 2.x Instructions

Once the channel has been created, you can start the interactive Web UI.

```
java -jar Cacophony.jar --run
```

This will print `Cacophony interactive server running: http://127.0.0.1:8000`.  You can now open this in your browser:  [http://127.0.0.1:8000](http://127.0.0.1:8000).

### Follow Demo Channel (for 2.0)

From here, the best way to get started is to follow the demo channel.  Go to [http://127.0.0.1:8000/following.html](http://127.0.0.1:8000/following.html) and enter the demo channel key (`z5AanNVJCxnJ6qSdFeWsMDaivGJPPCVx8jiopn9jK7aUThhuQjhERku`) in the box and click "Check User".

This will load the information about the demo user and give you the option to follow them.  Here, click "Start Following User".  This will begin following them (which may take a while) but will reset the UI to show that they are now followed once ready.  Clicking on the user, once they are followed, will show you the list of posts they have made.

### General Usage

The options on the left or top of the page allow for navigation but here are some common actions:

* View or change your user details:  [http://127.0.0.1:8000/user.html](http://127.0.0.1:8000/user.html).  Note that this also where you can see your `Public Key` to give that out to other users who may want to follow you.
* Check the content from the users you follow:  [http://127.0.0.1:8000/following.html](http://127.0.0.1:8000/following.html)
* Create and publish videos/posts:  [http://127.0.0.1:8000/publish.html](http://127.0.0.1:8000/publish.html)
* Stop the server (makes sure nothing is still running):  [http://127.0.0.1:8000/status.html](http://127.0.0.1:8000/status.html)


## Version 1.x Instructions

Version 1.x didn't have the Web UI so each command must be issued via the command-line.

NOTE:  These commands are still supported in version 2.x but the Web UI is typically friendlier to use.

### Follow Demo Channel

There is a channel where posts and videos related to Cacophony development are posted so following this channel is a good way to test out the rest of the basic features.  Cacophony channels are generated keys, so they are just long strings of characters.  The demo channel's key is `z5AanNVJCxnJ6qSdFeWsMDaivGJPPCVx8jiopn9jK7aUThhuQjhERku`.

```
java -jar Cacophony.jar --startFollowing --publicKey z5AanNVJCxnJ6qSdFeWsMDaivGJPPCVx8jiopn9jK7aUThhuQjhERku
```

If you see `Follow successful!`, then you are now following the demo channel.

### Generate Output

The best way to navigate Cacophony is to generate a web page which your browser can view.

```
java -jar Cacophony.jar --htmlOutput --directory output
```

If you see `HTML interface generation complete!`, then this worked.  You can now open the URL it gave you with your browser (starts with `file:/`).

From there, you can click on "Users you Follow" to start navigating the content from the demo channel.

You are now connected to the Cacophony network!