This tutorial leads you through all that is need to get started working with Sqwidget to build you own easily-deployable widget.  We begin with a very simple embedded block of text and move all the way through to something a lot more complex and useful. 

But first, a little bit of architecture of Sqwidget will help you work out what we are trying to do.

A Sqwidget widget is put in a page using a small piece of html embed code that contains a `<div>` element that the resulting widget will be put into, and a `<script>` element to load `sqwidget.js`, Sqwidget's core code.  So, you need to put this embed code on any page where you want your widget to appear.

Here's the simplest possible embed code:

```html



```