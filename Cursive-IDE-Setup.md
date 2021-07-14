
# Setting up Metabase in Cursive IDE

[Video walkthrough here](https://www.loom.com/share/e32a3c0210e84a11b460c1888151a4fa)

## Project import

Use _File_ / _Open_, and browse to the root source directory (i.e. the one containing the topmost `project.clj`).  Cursive should be able to import the Leiningen project automatically, although there are some quirks with its parsing of the project file (you will see some extraneous "profiles" that it detects, which seem safe to ignore).

Once imported, in the Leiningen menu, check the `dev` and `test` profiles, and sync the project again.

## Running the REPL

Cursive supports both "local" and "remote" REPL configuration types.  We make use of both.

### Local REPL

The local REPL is useful for working with most of the core Metabase code (i.e. everything under the top level `src` and `test` directories).  You can configure it as follows:

1. Click _Debug_ / _Edit Configurations_
1. Click + (Add New Configuration)
1. Scroll down to _Clojure REPL_, click _Local_
1. Choose _nREPL_ for "Which type of REPL to run"
1. Choose _Run with Leiningen_ for "How to run it"
1. For _Profiles_, enter: `+dev,+repl`
1. Under _Environment_, enter: `INHUMANE_TEST_OUTPUT=0`

[[/images/screenshots/cursive/Local_REPL.png|Local REPL config screenshot]]

### Remote REPL

You can use the remote REPL to debug drivers (which are loaded dynamically), or any other task that requires something closer to the canonical `lein repl` setup.

In Cursive, set up a remote REPL configuration as follows:

1. Click _Debug_ / _Edit Configurations_
1. Click + (Add New Configuration)
1. Scroll down to _Clojure REPL_, click _Remote_
1. Choose _nREPL_ for "Connection type"
1. Choose _Use port from nREPL file_ for "Connection details"
1. Choose _Use standard port file_ (this, and the previous, should be the defaults)

[[/images/screenshots/cursive/Remote_REPL.png|Remote REPL config screenshot]]

In addition, set up a remote JVM debug configuration if you want to hit breakpoints:

1. Click _Debug_ / _Edit Configurations_
1. Click + (Add New Configuration)
1. Scroll down to _Remote JVM Debug_
1. Enter an arbitrary port number under _Port_
1. Copy the _Command line arguments for remote JVM_
1. In your terminal (or environment init, etc.), set `JAVA_OPTS=<entry from previous step>`

[[/images/screenshots/cursive/Remove_REPL_JVM_debug.png|Remote REPL JVM debug config screenshot]]

With both of these created, you can proceed to debug the REPL from Cursive.

1. From the terminal session, run `lein repl`
1. As soon as you see the `Listening for transport dt_socket at address:...` line, you can connect the Remote JVM Debug config you set up in the last step by selecting it and clicking _Debug_
1. Once the REPL is fully started up (i.e. `nREPL server started on port...`), you can connect the Remote REPL config to it by selecting it and pressing _Run) (play icon)
1. For any files in which you want to set breakpoints, which aren't under a source root (ex: our drivers), either _Add source root_ or _Add test root_ as appropriate, then run your test.  These must be re-established if you ever sync the Leiningen project again via Cursive.

[[/images/screenshots/cursive/Add_source_root.png|Add source root screenshot]]

Note that in this mode, most of the output goes to the terminal, and not to the REPL window in Cursive.

## Known Issues

There is a bug in detecting profiles for Metabase in Cursive.  Reported [here](https://github.com/cursive-ide/cursive/issues/2487) (no known negative effects from this as of now).

## Code Style and Formatting

The goal is to follow the [the style guide](https://guide.clojure.style/) as closely as possible.  Supposedly, this happens out of the box with Cursive, but from my experience, the following tweaks have to be made:

* Enable `Default to Only Indent` under Editor/Code Style/Clojure/General

**TODO**: once this is all sorted out, export code style settings file and share it here (or check into source control)

## Macro Recognition

As explained [here](https://cursive-ide.com/userguide/macros.html), Cursive can be instructed how to identify project-specific macros.  There are many of these in Metabase, so doing this exercise can improve the experience of editing and navigating our projects.

In order to do this, put the cursor over a reference to one, then open context actions (⌥⏎), then select `Resolve <x> as...`, and either pick one of the main options, or choose `Specify...`.

* `toucan.models/defmodel` -> `Specify...`/`clojure.core/defrecord`
* `potekmkin.types/defprotocol++` -> `Specify...`/`clojure.core/defprotocol`
* `metabase.models.setting/defsetting` -> `def`

**TODO**: share these once ironed out (from _Languages & Frameworks_/_Clojure_/_Symbol Resolution_)
