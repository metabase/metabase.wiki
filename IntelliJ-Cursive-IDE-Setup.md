
# Setting up Metabase in IntelliJ/Cursive IDE

[Video walkthrough here](https://www.loom.com/share/e32a3c0210e84a11b460c1888151a4fa)

**Note**: this video is slightly outdated and still imports the single top level project, and does not do the Search for projects recursively version outlined below, and only uses Leiningen (not `deps.edn`).  But the REPL and debugger setup should still be up-to-date.

## Project import

**NOTE**:
Metabase used Leiningen through version `x.40`, then switched to `deps.edn` as of `x.41` (see [here](https://github.com/metabase/metabase/wiki/Migrating-from-Leiningen-to-tools.deps)).  If you are working with a branch that is still based on Leiningen, you can follow the steps below.  There will also be a section for `deps.edn` (if working with `0.41` or later).  You can switch between branches/build systems and use the "Refresh" functionality as described below.  You may also find that when doing this, you need to re-add the topmost `project.clj` file or `deps.edn` file for the "root" module.

### Leiningen

Since we have nested projects (ex: for our built-in drivers), we use [these steps](https://cursive-ide.com/userguide/leiningen.html#working-with-multi-module-projects) when setting up the IntelliJ project.

Use _File_ / _New_ / _Project From Existing Sources_, and browse to the root source directory (i.e. the one containing the topmost `project.clj`).  Make sure the _Search for projects recursively_ option is checked, and choose an OpenJDK 11 SDK (or create one if you don't have it yet).  After that, Cursive should be able to import the Leiningen project(s) automatically.  You may need to use the _Refresh Leiningen Projects_ option once after import for everything to resolve up correctly.

Once imported, in the Leiningen menu, check the `dev` and `test` profiles, and sync the project again.

If a module isn't set up (ex: source directory not detected), you can right click the nearest `project.clj` file in a parent directory (i.e. the containing module), and choose _Add as Leiningen Project_.

### `deps.edn`

Follow [these steps](https://cursive-ide.com/userguide/deps.html) to import the top level `deps.edn` project, and make sure to use the _Search for projects recursively_ option.

To Refresh, you can use the _Refresh Clojure Deps Projects_ button in the _Clojure Deps_ tool window.

[[/images/screenshots/cursive/Deps_tool_window.png|Clojure Deps tool window]]
	
Once imported, in the _Clojure Deps_ menu, check the desired aliases (ex: `drivers` and `drivers-dev` if doing work on drivers), and sync the project again.

If a module isn't set up (ex: source directory not detected), you can right click the nearest `deps.edn` file in a parent directory (i.e. the containing module), and choose _Add as Clojure Deps Project_.

[[/images/screenshots/cursive/Right_click_add_deps.png|Add deps.edn file as module]]

## Running the REPL

Cursive supports both "local" and "remote" REPL configuration types.  We can make use of both.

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
1. Choose _Use port from nREPL file_ for "Connection details" (this should be the default)
1. Choose _Specify custom port file_ and enter `.nrepl-port` (this is necessary because our frontend "hot build" initiated via `yarn build-watch` starts its own nREPL instance for `shadow-cljs`, and this can confuse IntelliJ here because both nREPL instances will be running; this value ensures that the remote debug config is always connecting to the backend nREPL)

[[/images/screenshots/cursive/Remote_REPL.png|Remote REPL config screenshot]]

Note that if you are using the hot frontend build (i.e. `yarn build-watch`), that process also starts an nREPL as part of the `shadow-cljs` build, and that can confuse Inte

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

## Frontend Debugging

We can essentially use the standard Node steps as described [here](https://www.jetbrains.com/help/idea/running-and-debugging-node-js.html#node_debugging_running_application).

1. Create a Debug configuration
1. Choose _Node.js_, and leave the default options under _Configuration_
1. Select _Browser / Live Edit_ and check _Open browser_, checking _with Javascript debugger_, and enter the URL as `http://localhost:3000` (changing the port number if necessary)
1. Save this configuration and click `Debug`.  The Node.js debugger should start, and Chrome should launch.  Log in/navigate around and breakpoints set within the `.js` and `.jsx` files should be getting hit.

## Known Issues

None as of now.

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
