This page describes running IPFS and Cacophony, linking out to pages for specific versions, given that Cacophony usage patterns differ sharply by those versions.

Basic usage will be printed when starting the program with no arguments (`java -jar Cacophony.jar`).

Common usage pattern is shown below.  These commands assume that any required `IPFS_PATH` variable has been set and that the `ipfs` binary is on your `PATH`.

Cacophony needs an IPFS key so it can publish your updates.  By default, it will use a key named `Cacophony` (attempting to create it, if not found).  This can be overridden by setting the `CACOPHONY_KEY_NAME` environment variable.

Note that, by default, Cacophony will store its own index data in the directory `~/.cacophony`, but this can be overridden by setting the `CACOPHONY_STORAGE` environment variable to point to the desired location.

Cacophony assumes that the local IPFS API server is accessible as `/ip4/127.0.0.1/tcp/5001`.  If this is not the case in your environment, the `CACOPHONY_IPFS_CONNECT` environment variable can be set to change it.

### Starting IPFS

Cacophony depends on access to an IPFS node's API gateway so start it up (this assumes default configuration):

```
# Initialize your IPFS repository (skip this if you already did this).
$ ipfs init

# Start the IPFS daemon in the background.
$ ipfs daemon &
```

Note that you can alternatively use the IPFS desktop application.

Now that you are ready to being using Cacophony, see the corresponding document for usage, based on the version you are using:

* [Version 1.x](https://github.com/jmdisher/Cacophony/wiki/Usage:-Version-1.x)
* [Version 2.x](https://github.com/jmdisher/Cacophony/wiki/Usage:-Version-2.x)
