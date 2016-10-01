Install
=======

*This information below is outdated. Follow this resource instead:* https://github.com/leksah/leksah#building-from-source 

Linux
-----
Here's a really simple, clean way to install Leksah on Linux.
These instructions worked with GHC 7.8.3 and leksah 0.14.1.
It should be easily adaptable to other platforms and versions, but YMMV.
Make sure that you have a new enough cabal for sandbox support.

```
$ mkdir -p build/leksah
$ cd build/leksah
$ cabal sandbox init
$ cabal install leksah
```

NB: This is not a permanent install, by any means.
But it is enough if you just want to try out Leksah
without dealing with too many dependency issues.

Windows as of 2016-07-24
------------------------
 ---Note: default installation options are good.

1. install [CygWin64](https://cygwin.com/setup-x86_64.exe) from [CygWin Install](https://cygwin.com/install.html)
2. install [minimal haskell platform 64bit](https://haskell.org/platform/download/8.0.1/HaskellPlatform-8.0.1-minimal-x86_64-setup-a.exe) from [Haskell Windows Platform](https://www.haskell.org/platform/windows.html)
install leksah
3. install [LekSah 64bit](http://www.leksah.org/packages/leksah-0.15.2.0-ghc-7.10.3.msi) from [Download LekSah-0.15.2.0](https://github.com/leksah/leksah/wiki/Leksah-0.15.2.0)

The LekSah installation will create a sample project called "leksah-welcome" in `%userprofile%\.leksah-0.15` (at least on Windows 10 Pro)

To test the installation with the sample package you aught to copy it to a desired location, create a workspace file for it, installed it's package dependencies, and run/build it. For example:

1. create a development container for convenience `md c:\lksh`
2. copy the default project into a sub-container here called `leksah-welcome` as follows: `xcopy  /s  %userprofile%\.leksah-0.15\leksah-welcome\*.*   c:\lksh\leksah-welcome\`

Next, launch LekSah and perform the following within it:

1. create a new workspace file with the sample package folder using "File -> New -> Workspace" and setting the filename to: `c:\lksh\leksah-welcome\leksah-welcome`. This new workspace is now open in LekSah.
2. add the copied sample package to this existing package to this newly created workspace using "Workspace -> Add Package" and finding, `c:\lksh\leksah-welcome\leksah-welcome.cabal`.
3. install dependencies required by the package using "Package -> Install Dependencies" 
4. compile and run the package using "Package -> Run"
5. observe, "Hello World", printed in the log displayed on the lower right panel.

Running
=======

Now, we can run it directly from the cabal sandbox like so:

```
$ PATH="$PATH:$(pwd)/.cabal-sandbox/bin"  .cabal-sandbox/bin/leksah
```

The first time Leksah starts up, it will generate its *metadata*,
which is just a cache of completion information.
If you have any personal projects (i.e. not on Hackage)
you'd like to use as dependencies, you can add them here.

NB: After you browse to a folder and select it,
be sure to click **Add** so that it is included in the metadata search.

When you're satisfied you have all of your projects,
click okay, and go grab a cup of coffee.
This process will take about an hour.

Using
=====

After the metadata has been generated,
the main window will pop up with a sample project inside.
Go ahead and play around with this project as much as you like.

***

When you're ready to work on your own code, this is how you do it.

1. Make a new directory somewhere.
This will be the *workspace* for your project.
`mkdir -p ~/proj/leksah/myfirst`

1. Now, we create the workspace file.
   1. In Leksah, choose `Workspace -> New` from the menu.
   1. Navigate to the `~/proj/leksah/myfirst` folder.
   1. Type in a name, like `myfirst`. Click *Save*.
   1. This will create a new workspace file,
      called `myfirst.lkshw`.

1. Now, create a new package.
  1. In Leksah, choose `Package -> New`.
     The Create New Package dialog appears
  1. Choose a name, like `myfirst`.
  1. Leave the other fields alone,
     but check the third field, *Existing package to copy* and then select hello from the dropdown box
  1. Click create package.

1. If you check the files tab in the side-bar on the right side of the editor window,
   you'll notice that a new folder was created.
   If you drill down, you'll see a bona-fide cabal package,
   with a traditional layout.

   The reason that this project is *not* empty,
   is that it was copied wholesale from the *hello* project,
   which ships with Leksah.

File editing and automated compilation
--------------------------------------

1. Now, drill down to the `src` directory, and double click `hello.hs`.
1. The file opens in the editor window.
1. Make some changes.
   Change "Hello, World!" to "Hello, Universe!"

1. In the bottom half of the side-bar, click *Log*.
   You'll see that the package is being recompiled.
1. When it finishes, choose `Package -> Run` from the menu.
1. The package will run, and output "Hello, Universe!".
   This works despite the fact that we have not saved the file changes yet!
1. `$ cat ~/proj/leksah/myfirst/myfirst/src/hello.hs`
   Surprise, surprise! Leksah has saved the file automatically for us.

Using cabal sandbox
-------------------

You may have noticed that your little test package was built against and
installed to your personal cabal folder (`~/.cabal`). With such a little
package, this is hardly an issue; but robust handling of dependencies,
cabal sandbox is essential. Happily, Leksah supports cabal sandboxes.

1. Choose `Package -> Sandbox -> Init` from the menu-bar.
1. Rebuild your code. `Package -> Build`
1. Note in the log output that the cabal sandbox is now being used. Hooray!

Fundamentals
============

We've been throwing around some new terminology rather carelessly,
and now it's time to set the record straight.
The way this works is quite familiar to someone acquainted with another IDE,
but may be a tad confusing if you're used to the steps being performed together or behind the scenes.

* *Workspace*. A workspace is a container for a set of related packages.
  A workspace is accompanied by a *session*,
  which saves your editor layout and other ephemeral settings.
  Workspaces are similar to Visual Studio solutions.

* *Package*. A package is an ordinary cabal package that is included in your workspace.
  In fact, it doesn't contain any Leksah-specific configuration:
  the cabal file is enough to tell Leksah how to use it.
  Each package is a separate compilation unit.
  A package doesn't have to reside in the same folder as the workspace,
  but this is convenient, and generally considered good practice.
  Packages are akin to Visual Studio projects.

Files
-----

To support its operation, Leksah maintains the following files:

* `*.lkshw` Workspace file. Named after the workspace.
  This maintains all settings related to a workspace,
  including the list of packages.

* `*.lkshs` Session file. Named after the workspace.
  As mentioned above, this file tracks your editor layout,
  your open windows, file history, and what have you.
  A new session is written every time you save your workspace,
  overwriting the old.

* `*.cabal` Project file. Named after the project (as usual).
  Although this is not a Leksah-specific file,
  Leksah needs to read and write it.

Each of these files is plain text!
If you'd like to explore how Leksah works,
or figure out what information it's tracking,
just open the file and check it out.