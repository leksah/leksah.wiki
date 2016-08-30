Release Date: 2016-02-27

#### OS X (64 bit)
 * [leksah-0.15.2.0-ghc-7.10.3.dmg](http://www.leksah.org/packages/leksah-0.15.2.0-ghc-7.10.3.dmg) for use with GHC 7.10.3
 * [leksah-0.15.2.0-ghc-7.10.2.dmg](http://www.leksah.org/packages/leksah-0.15.2.0-ghc-7.10.2.dmg) for use with GHC 7.10.2
 * [leksah-0.15.2.0-ghc-7.8.3.dmg](http://www.leksah.org/packages/leksah-0.15.2.0-ghc-7.8.3.dmg) for use with GHC 7.8.3

#### Windows (64 bit)
 * [leksah-0.15.2.0-ghc-7.10.3.msi](http://www.leksah.org/packages/leksah-0.15.2.0-ghc-7.10.3.msi) for use with GHC 7.10.3
 * [leksah-0.15.2.0-ghc-7.10.2.msi](http://www.leksah.org/packages/leksah-0.15.2.0-ghc-7.10.2.msi) for use with GHC 7.10.2
 * [leksah-0.15.2.0-ghc-7.10.1.msi](http://www.leksah.org/packages/leksah-0.15.2.0-ghc-7.10.1.msi) for use with GHC 7.10.1
 * [leksah-0.15.2.0-ghc-7.8.4.msi](http://www.leksah.org/packages/leksah-0.15.2.0-ghc-7.8.4.msi) for use with GHC 7.8.4
 * [leksah-0.15.2.0-ghc-7.8.3.msi](http://www.leksah.org/packages/leksah-0.15.2.0-ghc-7.8.3.msi) for use with GHC 7.8.3

#### Linux
 * [Hackage, leksah-0.15.2.0](https://hackage.haskell.org/package/leksah-0.15.2.0) use these [instructions](https://github.com/leksah/leksah#installing-from-hackage) to build it.

### Notes

#### 0.15.2.0

##### User interface improvements

* Better Errors pane.
* Better Workspace pane.
* Menu reorganised (File -> New is now the place to make a new workspace or package).
* Files pane is gone (Workspace pane now includes files).
* HLint can be disabled in preferences.
* Modules pane includes the file path of Main modules (so you can tell which is which).

##### Basic Stack support (needs testing)

* If you have a `stack.yaml` next to your `.cabal` then Leksah will now use stack to build instead of cabal-install.
* Tools -> Update System Data should create Metadata for packages installed by stack.
* Multiple entries in `packages:` will not work well yet (error messages will not get processed correctly).

##### Bug Fixes

* Quickly stepping through code in GHCi mode no longer crashes Leksah
* Missing sandbox add-source dependency does not crash leksah
* OS X file timestamp resolution issue that caused new changes not to noticed when ":reload" took less than a second
* `leksah-server` process should terminate cleanly
* Replace All now includes occurrences above the cursor position


#### 0.15.1.4

* Lots of documentation added to the source code.
* File -> Open now asks to add the package the file belongs to.
* Default template used by Package -> New has been fixed up.
* GHCi mode works with when you have :set prompt in your ~/.ghci file.
* Panes have minimum size to make them harder to lose.
* Panes -> Browse and Panes -> Debug fixed (they now move the related child panes into them correctly).
* Package -> Run shows the Log pane (so you can see any stdout output).
* Cmd + C, Cmd + X and Cmd V now handled by Gtk+ on OS X instead of being in the Leksah keymap (this seems to make them much faster, though I am not sure why).  Cmd + Q is also changed, but still hangs for some reason [#142](../issues/142).
* Place holder text used to identify find and replace entry boxes on the find bar.
* Resolve Errors (Ctrl + R) now works when no editor pane has the focus.
* Background build now works when no package is active.
* OS X launch script uses `#!/bin/bash` [#138](../issues/138)

#### 0.15.1.3

Always uses the same main loop that the single threaded build used (even when using the threaded RTS).  This improves performance (particularly on Windows).

#### 0.15.1.2

New Features

* Errors pane is faster.
* Adding source marks does not trigger redraw of the whole GtkSourceView widget.

Bug Fixes

* Some threading issues (that could result in Leksah crashing) fixed.
* SIGINT issue that stops background builds from working on OS X and Linux has a work around.
* Reevaluation of the last expression is shown in Output pane on Windows.
* Docker build of Windows MSI file uses release version of Fedora 22 (was using the final beta).

#### 0.15.1.1

New Features

* Fullscreen works in OS X.
* Order of items in Errors pane improved.
* Selected error scrolls into view.
* Package operations like clean and configure now interrupt the running build.
* Middle mouse button should on tab should close it.

Bug Fixes

* Ctrl + J works when there are no errors (just warnings and lints).
* Some threading bugs fixed (this hopefully means less crashes).
* GHCi mode works with the NICTA course (was confused by the `:set prompt` in the `.ghci` file)
* voids multi line GHCi expressions when possible (NICTA course does not like them).

#### 0.15.1.0

New Features

* Errors Pane redesigned.
 * Shows errors as faster.
 * Errors sorted by importance.
 * Errors selected as you select text that caused them.
 * Background colour shows error type.
 * Error message is on on left.
* Uses threaded runtime so UI is still snappy while running HLint
* Package -> HLint runs HLint on all the files in the current package.

Bug Fixes

* Retina mode on OS X works in the DMG.
* Symbol lookup with Ctrl + mouse selects the word under the mouse pointer (was missing to the right).


#### 0.15.0.6

New Features

* HLint results are highlighted green in the editor pane (whenever the file is modified and saved).
* `Ctrl+R` will attempt to resolve the selected HLints (if there are no errors for it to resolve first).
* Icons are shown in the gutter for Errors, Warnings, HLints, Test Failures, Breakpoints and GHCi Context
* The interface list in the modules pane is now sorted. 

Bug Fixes

* Source based metadata collection for base package for GHC 7.10 has been fixed (delete `~/.leksah-0.15/metadata/base-4.*` to force an update).  Make the old leksah-server is not still running.
* Replacing text with find/replace is one action per replacement for undo (instead of a delete and insert)
* Typing `--` on a line by itself (or at the end of a line) does not turn into `-->`

#### 0.15.0.5

New Features:

* Improvements Preferences pane.
* Improvements Files pane.
* Module name validation in the Add Module dialog.
* Source mark icons in the left hand margin.
* Updated Leksah GtkSourceView style

#### 0.15.0.3

Bug Fixes:

* Adding dependencies to packages using Ctrl + R or the Package Editor works again.

#### 0.15.0.2

New features:

* File pane is now sorted nicely.
* New leksah-welcome package and default package templates.

Bug fixes:

* Attempting to opening non-text files does not crash.
* Should not crash if ghc-pkg is not found in your PATH.
* OS X startup script runs ~/.bash_profile (or ~/.profile) to get PATH.
* Windows version should not crash when evaluating expressions with GHCi.
