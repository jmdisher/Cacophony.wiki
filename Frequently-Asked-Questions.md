### Do I need to leave Cacophony running in order for other users to see my updates?

**Short answer**:  No.

**Long answer**:  You need to leave IPFS running in order for users to see your updates.  Cacophony must be run at least once every 24 hours to refresh its IPNS record in the network.  If Cacophony is left running (which is harmless as it uses very few resources), it will automatically update this so you don't need to worry about it.


### Why does the draft page's "post-processing" fail when I try to use it?

**Short answer**:  It depends on a local installation of `ffmpeg` which you likely don't have installed.

**Long answer**:  The web browser's video capture does a terrible job of compressing the video (likely because it wants to be real-time:  _fast_, not _small_).  Centralized systems will do this post-processing, on your behalf, when you upload a video (as they want to avoid the cost and poor performance of sending a large video to other users).  Since Cacophony has no central server, and nobody is allowed to change your content, you need to do this initial processing phase, yourself.  `ffmpeg` is a common open-source video processing tool which does a great job of compressing video data (in our experience, an 8x size reduction with comparable quality is common).


### Can I change what the draft "post-processing" is doing?

**Short answer**:  Yes, you can add the `--overrideCommand "COMMAND HERE"` option after the `--run` option when running the interactive server.  This can be whatever you want it to be, so long as it accepts the input video on standard input and writes the processed video to standard output.

**Long answer**:  The default command is based on some local experimentation on an Ubuntu Linux system but is likely not ideal for all circumstances:  `ffmpeg -i -  -c:v libvpx-vp9 -b:v 256k -filter:v fps=15 -c:a libopus -b:a 32k -f webm  -`.  `--overrideCommand` will allow you to change this to whatever you want but **BE CAREFUL** as this command is run directly on your machine, as the user running Cacophony, so make sure it isn't a command you wouldn't run, yourself.  As long as the command accepts input video via standard input and writes output video to standard output, Cacophony will be able to use it and will even be able to detect progress for the UI progress bar (this is based on how much of the input file has been sent into the command - if the tool applies appropriate back-pressure, the progress bar will seem sensible).


### Why don't you just pin an entire directory of the user's videos?

**Short answer**:  While that would work, it would be inflexible to the point where local caches would grow unbounded and only addresses a small part of the system

**Long answer**:  This approach makes sense when doing full synchronization of a directory of data across multiple nodes, as it is a one-liner.  From there, some naming convention or internal meta-data could be used to materialize a high-level meaning on top of this data.  It could then be updated as new content was added, via IPNS.  This would have the downside of requiring that all the data be synchronized, all the time, which wouldn't be feasible within Cacophony's goals.  Not only would this make it difficult to control partial synchronization and and the periodic data eviction, but the bulk of the design _is_ the meta-data, which would still need to be addressed, in any system.


