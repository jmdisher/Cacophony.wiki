### Get IPFS and Cacophony

In order to use Cacophony, you will need an [IPFS node](https://ipfs.io/) ([go-ipfs directy downloads](https://dist.ipfs.io/#go-ipfs)).

Download the [latest Cacophony release](https://github.com/jmdisher/Cacophony/releases) and unzip it.

Note that Cacophony requires **Java 16** or later.

### Start IPFS

Once that is installed or on your `PATH` (or just use the absolute path in these instructions), you will need to init the IPFS storage repository and then start it in daemon mode so that Cacophony can use it.

```
$ ipfs init
$ ipfs daemon
```

It should print a line which looks like `API server listening on /ip4/127.0.0.1/tcp/5001`.  This will be important later.

Note that you need to leave the IPFS daemon running in order to use Cacophony.

### Create Cacophony Channel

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

### Follow Demo Channel

From here, the best way to get started is to follow the demo channel.  Go to [http://127.0.0.1:8000/following.html](http://127.0.0.1:8000/following.html) and enter the demo channel key (`z5AanNVJCxnJ6qSdFeWsMDaivGJPPCVx8jiopn9jK7aUThhuQjhERku`) in the box and click "Check User".

This will load the information about the demo user and give you the option to follow them.  Here, click "Start Following User".  This will begin following them (which may take a while) but will reset the UI to show that they are now followed once ready.

NOTE (version 2.0):  There is currently a bug where the list of posts from newly-followed users don't appear in the list until the server is restarted.  This will be fixed soon!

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