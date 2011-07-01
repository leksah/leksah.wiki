Plugins
=======

The aim is to build Leksah on a modular base, so that it is easy to add extensions or to modify
its behaviour. As well it is possible to build other GUI Apps on the base of the billeksah packages,
which provides the plugin mechanism, a generic state mechanism and plugins for window handling, 
dialogues, etc.. 

We want to support dynamic loading of plugins, and we achieve this with the plugins package
from cabal. However, currently this package hardly install on Windows (I don't know
the state on Mac). So we alternatively want to make the plugins work in a statically 
linked executable that includes code for all plugins included.

We currently don't want to support a reconfigure of plugins without restart, as we can easily live
with a restart after a change to the plugin configuration.

For us in the introduction of the plugin system, the plugin mechanism itself is not the problem,
but the problem lies in the monolythique architecture of Leksah. So currently we have one place were
we define the state, one place for the preferences, one place for definig keystrokes, one place for 
definig the menu. Now we have to reimplement Leksah, so that every plugin can add to the definition
of state, preferences, keystrokes, menu, ... So the big change (and chance) for us is, that we 
restructure all of Leksah, so that it has no longer it's monolithic character.

A plugin exposes an interface and we want to use Haskell for the definition of this interface. And
we don't want to restrict this interface in any way, so the best we can do is to use a standard 
Haskell module or a Cabal Haskell package as plugin entity. We get a defined Haskell interface
for free. So we decided:

_A plugin is simply a Cabal library package._ So what? Well, it is a cabal library package with 
some special properties:

_It exports a function with Type `StateM (PluginInterface event)`_

~~~~~ {.haskell .numberLines}
data PluginInterface event =
    PluginInterface {
        piName    ::  String,
        piVersion ::  Version,
        piEvent   ::  PEvent event,
        piInit1   ::  BaseEvent -> EventL event -> StateM (),
        piInit2   ::  BaseEvent -> EventL event -> StateM (),
        } 
~~~~~

A plugin has a name and a version. 
_The convention is that name and version equals the cabal package name and version_.

Every plugin exposes an event, which gives it the possibility to inform interested 
plugins about changes. See the section on [Events](#Events).

Every plugin exposes two initialization functions, which are called at start-up.
In the first init round, you can do any local initialisation. In the second ini round 
you can register events.


The StateM monad type is explained in section [State](#State).

Plugin registration
-------------------

_Every plugin needs a configuration file, which is named with 
`piName-version.lkshp` (E.g. `billeksah-pane-1.0.0.lkshp`) ._ 

Beside the name and the version (remember that this should equal the name and version
of the corresponding cabal package) the file gives a module `Module` and a 
function name `Interface`, which are used to dynamically load the PluginInterface. 

The prerequisites is a bit like the `build-depends` field of a cabal package description.
The differences are:

* only list plugins, and no other library packages
* version bounds are specified simply with a possible upper and lower bound.
* different syntax, 

An example plugin specification file looks like:

~~~
Name of the plugin: "leksah-main"
Version:            1.0.0
Module:             "Leksah"
Interface:          "leksahPluginInterface"
Prerequisite list:  [(billeksah-pane,any,any)]
Synopsis:           ""
~~~

Finally a plugin configuration file with the extension `.lkshc` needs to be
specified. This file gives (beside a name and a version of the configuration) 
a list of plugins with possible version restrictions, which shall be loaded 
when starting up the application. It may e.g. look like this:

~~~
Name of the config: "LeksahStandard"
Version:       1.0.0
Plugin list:   [(billeksah-forms,1,1.1),(billeksah-pane,1,1.1),(leksah-main,1,1.1),(leksah-plugin-pane,1,1.1)]
Synopsis:      "The standard Leksah plugin config"
~~~

Before loading the plugins, all needed plugins specs are collected recursively from the 
specified packages and its prerequisites and then the list gets sorted, so that for every plugin, 
its prerequisites precede them in the list. So the order in the plugins field doesn't matter.
For every plugin the highest possible version number gets selected from the version restrictions.

You can start your application by typing `billeksah-main path-to-config/config-name.lkshc`, when

* the cabal packages of the plugins are installed 
* spec files for the plugins are provided (in the same folder as the config file)
* a config file lists the plugins to load


Events
------

You can use this simple interface to use the event system:

~~~ {.haskell .numberLines}
makeEvent :: forall alpha. Typeable alpha => String -> StateM (PEvent alpha)
    -- | Constructs a new event. The plugin name has to be unique!

getEvent :: Typeable alpha => String -> StateM alpha
    -- | Get the event from a plugin name (The type has to fit, otherwise an error will be thrown).

registerEvent :: PEvent alpha -> Handler alpha -> StateM ()
    -- | Registers an event handler for this event

triggerEvent :: Typeable alpha => String -> alpha -> StateM alpha
    -- | Triggers the event with the provided value
~~~

First of all you need to specify the event your Plugin can trigger. Let us assume you want 
to know the world when you have made it, or you have failed, Then your code make look like this:

~~~ {.haskell .numberLines}
pluginName = "billeksah-demo"

data DemoEvent = Ready | Failed
        deriving Typeable

makeDemoEvent ::  StateM(PEvent DemoEvent)
makeDemoEvent = makeEvent pluginName

triggerDemoEvent ::  DemoEvent -> StateM(DemoEvent)
triggerDemoEvent = triggerEvent pluginName

getDemoEvent ::  StateM (PEvent DemoEvent)
getDemoEvent = getEvent pluginName

registerDemoEvent ::  Handler DemoEvent -> StateM ()
registerDemoEvent handler = getDemoEvent >>= \e -> registerEvent e handler
~~~ 

It is a good convention to use the interface with the event name as a string only 
inside the defining module, and otherwise only use the interface, as otherwise
you can get hard to track cast errors. 

State
-----
