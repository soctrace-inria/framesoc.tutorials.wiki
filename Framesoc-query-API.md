# Summary

This page describes how to use the Framesoc query API. The tutorial has been developed using Eclipse Luna and Framesoc v1.0.6. The corresponding source code is available in the `fr.inria.soctrace.framesoc.tutorials.query` plugin of this repository.

# Requirements 

* Configure a working Framesoc development environment, as described [here](https://github.com/soctrace-inria/framesoc/wiki/Framesoc-development-environment-setup).
* Learn to create a Framesoc tool, as described [here](https://github.com/soctrace-inria/framesoc.tutorials/wiki/Create-a-new-Framesoc-tool#create-the-framesoc-tool-plugin). Only the creation of the plugin is necessary for this tutorial.

# Introduction
```TODO: provide a summary of the principles of the query objects and the different types of conditions```

```TODO: introduce the search interface```

More details about the query API and the high level search interface are available in the [Technical Report RT-427 ](https://hal.archives-ouvertes.fr/LIG_SRCPR_NANOSIM/hal-00719745v1) (subsections 4.1.3 and 4.1.4).
Note that the package names used in this report may not be up to date with the current ones, but the concepts are unchanged.

# Tutorial

## Create a Framesoc tool plugin
We will create here an empty Framesoc tool plugin. We will use its `launch()` method to execute some code using the query API.

- Create a Framesoc tool plugin (read [this](https://github.com/soctrace-inria/framesoc.tutorials/wiki/Create-a-new-Framesoc-tool#create-the-framesoc-tool-plugin) for more details), using the following names for the extension points details:
    - id: `fr.inria.soctrace.framesoc.tutorials.query`
    - class: `fr.inria.soctrace.framesoc.tutorials.Query.QueryTool`
    - type: `ANALYSIS`
    - name: `Framesoc Query Tool`
    - doc: `Launch the tool and enjoy.`

- You should be able to launch the tool from the Framesoc menu, but nothing should happen then, as the `launch()` method of the `QueryTool` is still empty.

## Query API basics
TODO
## Using simple conditions
TODO
## Using composite conditions
TODO
## Some examples
TODO
### Event queries
TODO
### Trace queries
TODO
### Analysis result queries
TODO
## Using the high level search interface
TODO
