# Summary

This page describes how to create a new Framesoc tool. Within this tutorial we also provide some usage example of the Framesoc Bus and the query API. The tutorial has been developed using Eclipse Luna and Framesoc v1.0.6. The corresponding source code is available here: `TODO`.

# Requirements 

* Configure a working Framesoc development environment, as described [here](https://github.com/soctrace-inria/framesoc/wiki/Framesoc-development-environment-setup).

# Introduction

A Framesoc tool is an Eclipse plugin extending the `fr.inria.soctrace.framesoc.core.tool` extension point defined in the `fr.inria.soctrace.framesoc.core` plugin. A Framesoc tool can be launched by Framesoc, perform an analysis and produce analysis results. These results can be stored in the Framesoc database. More details about tool and analysis result representation in the Framesoc datamodel are available in the [Technical Report RT-427 ](https://hal.archives-ouvertes.fr/LIG_SRCPR_NANOSIM/hal-00719745v1).

# Tutorial

## Create the Framesoc tool plugin

* Create a new plugin: _File -> New -> Plug-in Project_.
  - specify as project name `fr.inria.soctrace.framesoc.tutorials.tool` and press _Next_.
  - do not change anything and press _Next_ again.
  - uncheck the _Create a plug-in using one of the templates_ option, then press _Finish_.
  
* Open the file `META-INF/MANIFEST.MF`, if not already opened automatically, to add the required dependencies.
  - this file is normally opened using the [Plug-in Manifest Editor](http://help.eclipse.org/luna/index.jsp?topic=%2Forg.eclipse.pde.doc.user%2Fguide%2Ftools%2Feditors%2Fmanifest_editor%2Feditor.htm).
  - in this editor, select the _Dependencies_ tab and press _Add_.
  - a dialog is shown: in the text field write `fr.inria.soctrace.lib` and add all the plugins of the Framesoc library.
  - press _Add_ again, and this time write `fr.inria.soctrace.framesoc` in order to add the plugins `fr.inria.soctrace.framesoc.core` and `fr.inria.soctrace.framesoc.ui`.
  - at this point your list of required plugins should contain:
```
 org.eclipse.ui
 org.eclipse.core.runtime
 fr.inria.soctrace.lib.model
 fr.inria.soctrace.lib.query
 fr.inria.soctrace.lib.search
 fr.inria.soctrace.lib.slf4j
 fr.inria.soctrace.lib.storage
 fr.inria.soctrace.lib.utils
 fr.inria.soctrace.framesoc.core
 fr.inria.soctrace.framesoc.ui
```

* Create the tool extension.
  - open the _Extensions_ tab and press _Add_.
  - write `fr.inria.soctrace.framesoc.core.tool` in the filter, and select the corresponding extension point.
  - press _Finish_
  - right-click on the extension you just created, then _New -> tool_.

* Fill the extension point details.
  - the documentation of the extension point fields can be accessed selecting the `fr.inria.soctrace.framesoc.core.tool` line and clicking on _Show extension point description_ on the right.
  ```
id - The ID of the tool. This is NOT the database ID. It is an identificator having the same format of java packages (i.e., x.y.z.k). Note that each tool must have a globally unique id in the system.
class - The main class of the tool, extending the FramesocTool abstract class. See its documentation for more details.
type - The type of the tool.
name - The name of the tool. Note that each tool must have a globally unique name in the system.
doc - Launching documentation: the list of arguments that should be passed to the tool. See IFramesocTool interface documentation for more details
```
  
  

  
TODO

  - create plugin 
  - create extension

## Get the input

TODO

  - create the input object: radio buttons (types, producers)

## Create a view
  - extension point

## Using the Framesoc Bus

TODO
- pub sub to display selected trace in text box
  - create layout
  - create textbox
  - handle event and modify text

## Using the Framesoc query API

TODO 

- perform query on event type or producers and display them in list
  - explain query objects (write another tutorial)