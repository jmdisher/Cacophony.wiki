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


### Following new users

Much like in the example above, if a Cacophony user gives you their public key (starts with `z`), then you can look them up and begin following them:  http://127.0.0.1:8000/following.html


### Posting content

If you just want to follow other users, you don't need to create a channel.  If you do want to begin posting content and attracting followers, you will need to create a channel key (which you can share to others so they can follow you), and begin publishing posts.

Create a new channel by filling in the box with a name (name is just the name it will have in the system, not a permanent public name) and click "Create Channel" on the status page:  http://127.0.0.1:8000/status.html

From there, you can create a draft and publish it from the publish page:  http://127.0.0.1:8000/publish.html


# Older versions (pre-3.0)

For more details of usage for earlier versions:

* [Version 1.x](https://github.com/jmdisher/Cacophony/wiki/Usage:-Version-1.x)
* [Version 2.x](https://github.com/jmdisher/Cacophony/wiki/Usage:-Version-2.x)
