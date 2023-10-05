This page describes the high-level clustering of packages in the Cacophony reference implementation, their connections, and respective responsibilities.

[![Package relationships](https://raw.githubusercontent.com/wiki/jmdisher/Cacophony/img/packages.jpeg)](https://raw.githubusercontent.com/wiki/jmdisher/Cacophony/img/packages.svg)

## ROOT

This is where the execution starts.  It includes the `main` method, command-line parsing, and the `IpfsConnection` object used for interacting with the local IPFS node.

Based on the provided options, will call out to the appropriate [command](#commands).


## Interactive

This is where the interactive server and its top-level entry-points are defined (this _interactive mode_ is invoked when using `--run` on the command-line).  This is also where the background operation runner and video processing wrapper exist, since they are only used when in interactive mode.

While some of the entry-points call out to [caches](#caches), they generally call back into the [commands](#commands).


## Commands

The high-level operations within the system.  These correspond directly to command-line options or can be invoked directly from the corresponding interactive entry-points.

The command runner used by the interactive server is also defined here.

Note that these call out to many of the other high-level packages since they are the top-level units of _intent_.


## Caches

Most of the read-only operations in the system operate by reading from this collection of in-memory caches, built during start-up and maintained as the system runs.

This means that they need to interact with the data in [projections](#projection) and the algorithms in [logic](#logic).


## Projection

This package contains all of the high-level data storage objects treated as _authoritative_ during the run (that is, not a cache).  They are so-named as they are _projections_ of the on-disk source of truth (which is an opcode stream - not just the data structures).

Due to how this data is built, it has a close relationship with the [data](#data) and [local data](#datalocal) packages but also some of the algorithms in [logic](#logic).  Access to these, during runtime, as granted via the [access package](#access).


## Logic

This package contains most of the miscellaneous logic algorithms used by the rest of the system.

As a result of this _misc_ nature, it has connections to many other packages.


## Access

In order to simplify locking (shared or exclusive) and write-back decisions, this package is used to grant access to local data and network operations (in the case of tracking what files are pinned, these operations aren't as distinct as one would assume).

Due to these responsibilities, it often calls into [projection](#projection), [data](#data), and [global data](#dataglobal).


## Data

This package is the gateway to the local storage but also accesses the network in order to build the pin cache, during start-up.

This local data responsibility means it has a close relationship with [projection](#projection) and [local data](#datalocal).

This pin cache construction (and sometimes data migration) responsibility means that it also needs to access [scheduler](#scheduler) and [global data](#dataglobal).


## Testutils

This package mostly just exists to support the _fake_ running mode used to test UI changes, in isolation.

It isn't relevant in normal operation of the system.


## Data.global

This collection of packages manages the glue code and XSD logic associated with serializing and deserializing the on-IPFS XML meta-data which describes a Cacophony channel.

As such, it is very low-level, only depending on [utils](#utils) and [types](#types).


## Scheduler

The network IO scheduler and its associated future objects.  This is how most of the system interacts with IPFS as it provides a high-level future interface.

As it is so low-level, it only depends on [utils](#utils) and [types](#types).


## Data.local

This collection of packages describes how to read and write various versions of the on-disk data model.  Note that, aside from drafts, the core system data is described as a stream of opcodes which are interpreted during start-up.

As it is so low-level, it only depends on [utils](#utils) and [types](#types).


## Utils

Low-level utilities used by most of the other packages in the system.  Some utilities are universal and low-level (like the `Assert` class), while others exist here since they are self-contained and are used in the core logic of a few other packages, which otherwise have no relationship (such as the `WorkQueue` class).

It only depends on [types](#types).


## Types

The common types used across the system.  There is almost no behaviour in this package, beyond maybe some parsing helpers related to the types.  Some of the types here are truly universal (such as `IpfsFile`) while others are just here since they have multiple consuming packages which are otherwise unrelated (like `DataSerializer`, for example).


# Key Classes

When trying to understand how the implementation works, it can be useful to know the highlights of where specific pieces of the implementation fit.  This list of key classes exists as a sort of jumping-off point for understanding where specific pieces of functionality are rooted:

* [Cacophony](https://github.com/jmdisher/Cacophony/blob/master/src/com/jeffdisher/cacophony/Cacophony.java):  The location of `main()` which calls out to parse the command line, sets up the initial environment, and executes the command.
* [InteractiveServer](https://github.com/jmdisher/Cacophony/blob/master/src/com/jeffdisher/cacophony/interactive/InteractiveServer.java):  The top-level of the REST/WebSocket server where the in-memory caches are built, web end-points are registered, and where the main thread waits for server shutdown.
* [GlobalData2](https://github.com/jmdisher/Cacophony/blob/master/src/com/jeffdisher/cacophony/data/global/GlobalData2.java):  Where the XSD schemas are loaded and applied when reading/writing the associated classes.
* [RealConfigFileSystem](https://github.com/jmdisher/Cacophony/blob/master/src/com/jeffdisher/cacophony/data/local/RealConfigFileSystem.java):  The class which provides direct access to the local filesystem for the opcode stream and drafts.
* [LocalDataModel](https://github.com/jmdisher/Cacophony/blob/master/src/com/jeffdisher/cacophony/data/LocalDataModel.java):  Contains all the projections of the on-disk data, manages the read-write lock around these structures, and manages writing changes to disk.
* [BackgroundOperations](https://github.com/jmdisher/Cacophony/blob/master/src/com/jeffdisher/cacophony/interactive/BackgroundOperations.java):  The scheduler for background followee refresh and home channel republication.
* [MultiThreadedScheduler](https://github.com/jmdisher/Cacophony/blob/master/src/com/jeffdisher/cacophony/scheduler/MultiThreadedScheduler.java):  Provides the `Future*` objects so that the network can run in the background.
* [VideoProcessor](https://github.com/jmdisher/Cacophony/blob/master/src/com/jeffdisher/cacophony/interactive/VideoProcessor.java):  The top-level class responsible for calling out to `ffmpeg`, on the local system, to compress the raw video.