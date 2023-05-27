Below is the sketch of the development and release plans for Cacophony.  This should be considered a living document as it will be updated in response to releases, feature changes, or release schedule changes.

# Outline

At a high-level, Cacophony is currently has 3 releases planned:

* (DONE) **Version 1.0**:  Tech demo of basic functionality
  * (DONE) **Version 1.1**:  IO scheduling improvement
* (DONE) **Version 2.0**:  Usability and interactive UI
  * (DONE) **Version 2.1**:  Add some additional commands and improve general usage flow
  * (DONE) **Version 2.2**:  De-risk some 3.x support
* **Version 3.0**:  Multi-channel support and improved cache operations
  * **Version 3.1**:  Updated on-IPFS data model for enhanced discovery

## Version 1.0

This is done:  https://github.com/jmdisher/Cacophony/releases/tag/v1.0

This initial release is mostly just to demonstrate the idea, test out core functionality, and support early-adopter experimentation.  All interactions with the system are done using the command-line interface and there is no long-running Cacophony process.  It starts up to make a change to read some data, then terminates.  An HTML interface can be generated but only for reading content in the system and linking to the data in the running IPFS node.

### Version 1.1

This is done:  https://github.com/jmdisher/Cacophony/releases/tag/v1.1

This was planned as a way to incrementally develop and deploy the core technology requirements of version 2.0.  Specifically, the IO scheduler it will require.  This should reduce the scope of version 2.0 changes to only the change required for the web UI.

## Version 2.0

This is done:  https://github.com/jmdisher/Cacophony/releases/tag/v2.0

This release is about improving usability and user-friendliness.  Concretely, this means that Cacophony will become a long-running process, hosting a web server.  The commands from version 1.0 will then become accessible via a dynamic web UI, including the ability to capture video/thumbnails from the user's web cam.  Since this will still be hosted at localhost, this won't require an HTTPS certificate.

The plan is to preserve the 1.0 command-line functionality for automation purposes (although a lock file will prevent doing both at once).

### Version 2.1

This is done (patched as 2.1.1):  https://github.com/jmdisher/Cacophony/releases/tag/v2.1.1

This release is about further improving common usage patterns and stabilizing interfaces to allow common usage idioms and potential plugability of the UI, in the future.  A key goal for this release is to begin looking more broadly to grow the conversation around native peer-to-peer applications on IPFS.

This release also introduced the `--quickstart`, `--editPost`, and `--rebroadcast` commands and removed the `--htmlOutput` command.

### Version 2.2

This is done:  https://github.com/jmdisher/Cacophony/releases/tag/v2.2

This release is mostly about de-risking changes required for 3.x but also has some small improvements.

Note that this is the first version which cannot interpret the data model from version 1.x.  This means that, if you want to update a channel which has only been used with version 1.x, you will need to update to 2.1.1, first.

## Version 3.0

Pre-releases for this version have begun:  https://github.com/jmdisher/Cacophony/releases/tag/v3.0-pre0

This release has 2 primary goals:

1. Add support for publishing multiple channels from the same installation
1. Expand cache versatility to allow more flexible followee caching as well as short-term explicit caching and permanent favourites caching

Work still remaining before release candidate:

* de-duplicate common JS idioms into utils.js
* add "channel selection" and "current channel" UI to relevant pages
* change "republish" to handle multi-channel
* add "create channel" and "delete channel" UI (probably in server status)
* release 3.0-pre1
* add prefs for maximum thumbnail (10 MB), video (1 GB), and audio sizes(100 MB) (in bytes)
* make sure that non-cached followee elements are correctly displayed as such and can be added to the explicit cache or followee cache
* replace hard-coded IPFS CIDs in tests with those built from the MockSingleNode helper
* release 3.0-pre2
* verify against IPFS 0.20.0
* release 3.0-rc1

### Version 3.1

This version is primarily about the introduction of a new on-IPFS data model to allow for better user discovery, further types of interaction, and expanded file attachment interpretations.  The on-IPFS data model changes will require some discussion before proceeding with these.

Sketch plans:

* "replyTo" support in data model
* updated "attachment" interpretation strategy
  * should we interpret octet-stream (and other unknown MIME) data as just "attachments"?

# Future?

Beyond version 3.1, there are no concrete plans.  Some ideas in the brainstorming pile are:

* Pluggable web UI:  Allow third-party web interfaces to be created, depending only on the Cacophony server's interface to maintain compatibility.  This is because those with front-end development talents and systems-level development talents rarely overlap so decoupling the project allows these concerns to be managed completely independently.
* Different kinds of content:  Cacophony could be trivially expanded from a video channel into web logging, image publications, general data distribution, etc.  The only limitation is deciding how to differentiate between them and present them appropriately.
* Encryption:  Given that all the data is currently public, which may not be desired, it may be convenient to support internal encryption/decryption of specific channels (assuming the decryption key was communicated some other way).
* Improved support for quasi-centralized gateways:  While the core of Cacophony is decentralized, gateways which curate selected data for specific communities or provide the hosting capabilities to mobile users will likely eventually be of interest.  It may be useful for this reference implementation to offer basic support for these use-cases.
* Should we create a JavaFX entry-point and build in order to side-step the Java dependency?