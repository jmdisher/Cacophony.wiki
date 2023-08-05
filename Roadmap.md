Below is the sketch of the development and release plans for Cacophony.  This should be considered a living document as it will be updated in response to releases, feature changes, or release schedule changes.

# Outline

At a high-level, Cacophony is currently has 3 releases planned:

* (DONE) **Version 1.0**:  Tech demo of basic functionality
  * (DONE) **Version 1.1**:  IO scheduling improvement
* (DONE) **Version 2.0**:  Usability and interactive UI
  * (DONE) **Version 2.1**:  Add some additional commands and improve general usage flow
  * (DONE) **Version 2.2**:  De-risk some 3.x support
* (DONE) **Version 3.0**:  Multi-channel support and improved cache operations
  * (DONE) **Version 3.1**:  Support reading on-IPFS data model v2
* (DONE) **Version 4.0**:  Switch to on-IPFS data model v2 and basic support for posting/showing replies and discussion threads
  * **Version 4.1**:  Rebuilt UI from the top-down to better reflect common use-cases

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

This is done:  https://github.com/jmdisher/Cacophony/releases/tag/v3.0

This release has 2 primary goals:

1. Add support for publishing multiple channels from the same installation
1. Expand cache versatility to allow more flexible followee caching as well as short-term explicit caching and permanent favourites caching

### Version 3.1

This is done:  https://github.com/jmdisher/Cacophony/releases/tag/v3.1

This version is intended to be a bridge between version 1 and version 2 of the on-IPFS Cacophony network data model.  This version will still write version 1 but will be able to read both versions.  Hence, switching to these version is recommended since it allows for that versatility, going forward.

## Version 4.0

This is done:  https://github.com/jmdisher/Cacophony/releases/tag/v4.0

Switch to on-IPFS data model v2 and basic support for posting/showing replies and discussion threads.

### Version 4.1

Cacophony, so far, has evolved from a system which was designed to demonstrate that this kind of peer-to-peer data model can be used to solve a real problem.  This worked, but resulted in a front-end user interface which was constructed in a more "bottom-up" fashion:  "What UI can be built on top of these commands?" as opposed to "How do we adapt/replace the commands to better reflect the UI needs?".

As a result, the plan is to completely rebuild the UI, effectively from scratch, to address specific usage patterns.

Additionally, there are plans to change the local data to better reflect more flexible data loading patterns.

Ideas in plan:

* Disable static content caching
* Allow for more ad-hoc data caching descriptions in storage
* Create a "CID blacklist" mechanism
* Replace most "index list" REST end-points with WebSockets (mostly a testing change and de-duplication)
* Create a "discussion tree" view
* Automatically fetch meta-data elements (and probably thumbnails) when navigating non-cached users, only asking for confirmation when fetching large video/audio leaf elements


# Future?

Beyond version 4.1, there are no concrete plans.  Some ideas in the brainstorming pile are:

* Pluggable web UI:  Allow third-party web interfaces to be created, depending only on the Cacophony server's interface to maintain compatibility.  This is because those with front-end development talents and systems-level development talents rarely overlap so decoupling the project allows these concerns to be managed completely independently.
* Different kinds of content:  New kinds of record extensions for file distribution, web logging (although this is already basically supported), photo albums, etc.
* Encryption:  Given that all the data is currently public, which may not be desired, it may be convenient to support internal encryption/decryption of specific channels (assuming the decryption key was communicated some other way).
* Improved support for quasi-centralized gateways:  While the core of Cacophony is decentralized, gateways which curate selected data for specific communities or provide the hosting capabilities to mobile users will likely eventually be of interest.  It may be useful for this reference implementation to offer basic support for these use-cases.
* Should we create a JavaFX entry-point and build in order to side-step the Java dependency?
* Create a "lite" version of Cacophony which can be purely hosted directly from IPFS, without any persistent process.  This would be limited in what it could do but could at least allow navigating the system and maybe some simple blogging