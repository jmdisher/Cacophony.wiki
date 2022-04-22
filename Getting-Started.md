### Get IPFS and Cacophony

In order to use Cacophony, you will need an [IPFS node](https://ipfs.io/) ([go-ipfs directy downloads](https://dist.ipfs.io/#go-ipfs)).

Download the [latest Cacophony release](https://github.com/jmdisher/Cacophony/releases) and unzip it.

Note that Cacophony requires Java 16 or later.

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

If you see `Channel created and published to Cacophony!`, then your channel is created.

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