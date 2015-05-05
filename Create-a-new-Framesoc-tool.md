# Summary

This page describes how to create a new Framesoc tool. Within this tutorial we also provide some usage example of the Framesoc Bus and the query API. The tutorial has been developed using Eclipse Luna and Framesoc v1.0.6. The corresponding source code is available here: `TODO`.

# Requirements 

* Configure a working Framesoc development environment, as described [here](https://github.com/soctrace-inria/framesoc/wiki/Framesoc-development-environment-setup).

# Introduction

A Framesoc tool is an Eclipse plugin extending the `fr.inria.soctrace.framesoc.core.tool` extension point defined in the `fr.inria.soctrace.framesoc.core` plugin. A Framesoc tool can be launched by Framesoc, perform an analysis and produce analysis results. These results can be stored in the Framesoc database. More details about tool and analysis result representation in the Framesoc datamodel are available in the [Technical Report RT-427 ](https://hal.archives-ouvertes.fr/LIG_SRCPR_NANOSIM/hal-00719745v1).

# Tutorial

## Create the Framesoc tool plugin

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
