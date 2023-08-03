## Get IPFS and Cacophony

In order to use Cacophony, you will need to run an [IPFS node](https://ipfs.io/) on your local machine.  Either the command-line or desktop node software will be required:

* [command-line kubo server](https://dist.ipfs.io/#go-ipfs)
* [IPFS desktop application](https://docs.ipfs.tech/install/ipfs-desktop/)

Download the [latest Cacophony release](https://github.com/jmdisher/Cacophony/releases) and unzip it.

Note that Cacophony requires **Java 16** or later.

## Start IPFS

If using the desktop client, you should just need to double-click it.  If using the command-line client, you will need to initialize the storage, first (assumes `ipfs` is accessible on your `PATH`):

```
$ ipfs init
$ ipfs daemon
```

In order to use Cacophony, you will need one of these running (for others to discover your content, IPFS will still need to run, even though Cacophony only needs to run once every 24 hours - it can also be left running and will automatically re-publish as needed).


## Start Cacophony

From the directory where you unzipped Cacophony, you will need to run this command:

```
java -Xmx32m -jar Cacophony.jar --run
```

This will start the interactive Cacophony server and you can begin using it:  http://127.0.0.1:8000/

An easy way to start viewing content is to follow the demo channel:  http://127.0.0.1:8000/following.html?queryKey=z5AanNVJCxnJ6qSdFeWsMDaivGJPPCVx8jiopn9jK7aUThhuQjhERku

You are now connected to the Cacophony network!


# Older versions (pre-3.0)

For more details of usage for earlier versions:

* [Version 1.x](https://github.com/jmdisher/Cacophony/wiki/Usage:-Version-1.x)
* [Version 2.x](https://github.com/jmdisher/Cacophony/wiki/Usage:-Version-2.x)
