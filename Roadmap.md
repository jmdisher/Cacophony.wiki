Below is the sketch of the development and release plans for Cacophony.  This should be considered a living document as it will be updated in response to releases, feature changes, or release schedule changes.

# Outline

At a high-level, Cacophony is currently has 3 releases planned:

* (DONE) **Version 1.0**:  Tech demo of basic functionality
  * (DONE) **Version 1.1**:  IO scheduling improvement
* (DONE) **Version 2.0**:  Usability and interactive UI
  * **Version 2.1**:  Add some additional commands and improve general usage flow
* **Version 3.0**:  Advanced caching and discoverability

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

This release is about further improving common usage patterns and stabilizing interfaces to allow common usage idioms and potential plugability of the UI, in the future.

Plans:

* are users followed missing from the new event API?
  * is this not correctly plumbed through?
* verify no differences with IPFS Desktop
* include a "quickstart" command to create a new channel, start following the demo channel, and refresh content
* create a basic "confirm" widget for all delete operations
* "edit post" interface and command
* "rebroadcast post" interface and command
* background "start following" and "stop following" logic
  * make sure that this waits in the right order, since the current approach doesn't give much information in the console
* verify that video processing fails with a useful error if command not found
* figure out why we can't get followee data after the system has been running a long time
  * is this when we fail a refresh?
* provide "combined" view, showing everything sorted by either when it was cached or when it was published
* create a common link to pre-populate follow interface
* formalize entire REST and WebSocket interface
* test what happens when the IPFS node is "full" when we try to pin
  * document how to update IPFS data store size


## Version 3.0

This release will be about improving discoverability and more dynamic cache usage.  For example, the user will be able to view arbitrary users/entries without first following them and will be able to "favourite" a post by anyone in order to keep it pinned locally.

Preliminary plans:

* update data model to support 3.x features
  * should we interpret octet-stream (and other unknown MIME) data as just "attachments"?
* favourites and explicit loading functionality
* make the "read description", and related commands, use the explicit cache


# Future?

Beyond version 3, there are no concrete plans.  Some ideas in the brainstorming pile are:

* Pluggable web UI:  Allow third-party web interfaces to be created, depending only on the Cacophony server's interface to maintain compatibility.  This is because those with front-end development talents and systems-level development talents rarely overlap so decoupling the project allows these concerns to be managed completely independently.
* Different kinds of content:  Cacophony could be trivially expanded from a video channel into web logging, image publications, general data distribution, etc.  The only limitation is deciding how to differentiate between them and present them appropriately.
* Encryption:  Given that all the data is currently public, which may not be desired, it may be convenient to support internal encryption/decryption of specific channels (assuming the decryption key was communicated some other way).
* Improved support for quasi-centralized gateways:  While the core of Cacophony is decentralized, gateways which curate selected data for specific communities or provide the hosting capabilities to mobile users will likely eventually be of interest.  It may be useful for this reference implementation to offer basic support for these use-cases.
* Should we create a JavaFX entry-point and build in order to side-step the Java dependency?