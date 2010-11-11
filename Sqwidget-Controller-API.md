
## Introduction

This is documentation of the API that Sqwidget presents to controller code.  Controller code is javascript that is contained in `<script>` tags in the `<head>` section of a widget source file.  Sqwidget evaluates controller code with a specific set of objects available.  This documents the use of controller code to perform configuration, render templates, manage Sqwidget plugins and other utility functions.

## Controller Code

When Sqwidget reads a widget source file, it looks for `<script>` tags containing javascript and executes these are what we call controller code.
    
When controller code is executed, it has the following available to the controller code:

`widget` - an object instance specific to this in-page widget.  You can have multiple widgets using the same source in the same page. This object will be unique for all of them.

`container` - the DOM element of the Embed code div, where the widget will be placed.  This is best used as the context in `jQuery(selector, context)` kind of accesses, to bound your jQuery selectors to inside the widget.

`jQuery` - the jQuery that sqwidget loaded that is available for you to use

`sqwidget` - a reference to the global Sqwidget object.

These objects gives the basics needed to get working on a widget in the controller code.

## Configuring Sqwidget

See [[Sqwidget configuration]] for details.

## Rendering Templates

## Plugins ##

## Stuff

