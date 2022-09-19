Below is the sketch of the development and release plans for Cacophony.  This should be considered a living document as it will be updated in response to releases, feature changes, or release schedule changes.

# Outline

At a high-level, Cacophony is currently has 3 releases planned:

* (DONE) **Version 1.0**:  Tech demo of basic functionality
  * (DONE) **Version 1.1**:  IO scheduling improvement
* **Version 2.0**:  Usability and interactive UI
* **Version 3.0**:  Advanced caching and discoverability

## Version 1.0

This is done:  https://github.com/jmdisher/Cacophony/releases/tag/v1.0

This initial release is mostly just to demonstrate the idea, test out core functionality, and support early-adopter experimentation.  All interactions with the system are done using the command-line interface and there is no long-running Cacophony process.  It starts up to make a change to read some data, then terminates.  An HTML interface can be generated but only for reading content in the system and linking to the data in the running IPFS node.

### Version 1.1

This is done:  https://github.com/jmdisher/Cacophony/releases/tag/v1.1

This was planned as a way to incrementally develop and deploy the core technology requirements of version 2.0.  Specifically, the IO scheduler it will require.  This should reduce the scope of version 2.0 changes to only the change required for the web UI.

## Version 2.0

This release is about improving usability and user-friendliness.  Concretely, this means that Cacophony will become a long-running process, hosting a web server.  The commands from version 1.0 will then become accessible via a dynamic web UI, including the ability to capture video/thumbnails from the user's web cam.  Since this will still be hosted at localhost, this won't require an HTTPS certificate.

The plan is to preserve the 1.0 command-line functionality for automation purposes (although a lock file will prevent doing both at once).

Plans:

* redesign FollowIndex management and cache interpretation
  * avoid the confusing depth in this call-stack where the FollowIndex is modified at several different levels
  * more explicitly document how we handle element-only cached elements versus data-leaf element caches
  * more explicitly allow cache to grow and shrink during different operations:  Allow it to grow to 150% target when refreshing cache or adding new followee, then shrinking to 90% of target when cleaning up (thresholds may be changed before implementation)
  * this new cache approach will also more correctly handle retries against IPFS when something goes wrong:  Grow first, shrink second - these actions, when in the correct order, can be retried without issue (they are essentially idempotent phases)
* create explicit "shrink and GC" operation to allow forced cache cleanup when prefs are changed (and invoke GC on IPFS node)
  * in the future, this can be used to avoid doing as much cleanup in cache update commands
* improve feedback in publish operation
* fix unit testing around JsonGenerator
* optimization of JsonGenerator postStruct
* **release 2.0-pre3**
* support audio-only posts
* allow selecting thumbnails and videos via drag+drop or file selector
* **release 2.0-pre4**
* make dynamic updates to data views
* build command scheduler (mostly for periodic poll operations, etc)
* incrementally develop paths for writable methods
* **release 2.0-pre5**
* create verbose mode (key-value verbose mode - makes for effective testing but also log details on error)
  * use env var, for now (maybe an option in later versions)
* should we interpret octet-stream data as just "attachments"?
* **release 2.0-pre6**
* further stress/improve command scheduler
* **release 2.0-rc1**
* fix issues and continue with release candidates
* **release version 2.0**

## Version 3.0

This release will be about improving discoverability and more dynamic cache usage.  For example, the user will be able to view arbitrary users/entries without first following them and will be able to "favourite" a post by anyone in order to keep it pinned locally.

A break-down of the pre-release steps will be provided once this work begins.

# Future?

Beyond version 3, there are no concrete plans.  Some ideas in the brainstorming pile are:

* Pluggable web UI:  Allow third-party web interfaces to be created, depending only on the Cacophony server's interface to maintain compatibility.  This is because those with front-end development talents and systems-level development talents rarely overlap so decoupling the project allows these concerns to be managed completely independently.
* Different kinds of content:  Cacophony could be trivially expanded from a video channel into web logging, image publications, general data distribution, etc.  The only limitation is deciding how to differentiate between them and present them appropriately.
* Encryption:  Given that all the data is currently public, which may not be desired, it may be convenient to support internal encryption/decryption of specific channels (assuming the decryption key was communicated some other way).
* Improved support for quasi-centralized gateways:  While the core of Cacophony is decentralized, gateways which curate selected data for specific communities or provide the hosting capabilities to mobile users will likely eventually be of interest.  It may be useful for this reference implementation to offer basic support for these use-cases.