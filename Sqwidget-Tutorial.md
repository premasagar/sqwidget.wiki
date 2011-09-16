This tutorial leads you through all that is need to get started working with Sqwidget to build you own easily-deployable widget.  We begin with a very simple embedded block of text and move all the way through to something more complex and more useful. 

All the examples here are available in the sqwidget repository at [[https://github.com/premasagar/sqwidget/tree/master/tutorials/]]

But first, a little bit of architecture of Sqwidget will help you work out what we are trying to do.

A Sqwidget widget is put in a page using a small piece of html embed code that contains a `<div>` element that makes a place that the resulting widget will be put into, and a `<script>` element to load `sqwidget.js`, Sqwidget's core code.  So, you need to put this embed code on any page where you want your widget to appear.

Here's the simplest possible embed code:

```html
    <div data-sqwidget="src:widget-source-file.html"></div>
    <script type="text/javascript" charset="utf-8" src="sqwidget.js"></script>
```

How does this work?  Well, once sqwidget.js is loaded it arranges to load jQuery for itself. Then, once the DOM is settled, sqwidget code is executed that goes and looks for any divs in the page that have a `data-sqwidget` attribute.  In this case, the `data-sqwidget` attribute is set to `src:widget-source-file.html`. This tells sqwidget to load the widget source from widget-source-file.html and use that to populate this div with the widget-source-file.html widget.

So, what is a widget source and how does it work?  

The widget source can be:

* a plain text document
* a snippet of html
* a full html specification file, which can include:
  * a default template in the html `<body>` which is rendered into the widget
  * `<style>` elements in the `<head>` that are added to the destination page
  * JavaScript `<script>` elements that are configuration or widget controller code
  * Templates contained in `<script type="text/template">` elements

So, let's start at the simplest and work up to a complex example.

## Hello World

The simplest widget is a text string that can be embedded somewhere else.  The embed code looks like this:

```html
<div data-sqwidget="src:helloworld.html"></div>
```

and the source file `helloworld.html` looks like this:

```html
hello world
```

The result here is that the string 'hello world' is embedded into the embed `<div>`.  Simple, and useful it you need to embed a little text file from somewhere into a page.
    
## Inserting an HTML snippet

```html
<div data-sqwidget="src:hellohtml.html"></div>
```

and the source file `hellohtml.html` looks like this:

```html
<strong>Colours</strong>
<ul>
    <li>red</li>
    <li>green</li>
    <li>blue</li>
</ul>
```
This inserts the given html snipped into the embed `<div>`.  This is useful for putting a snippet of html from one place into another.

## Using Templating

Sqwidget provides templating capabiltiies.   This example generates how we can execute javascript controller code when the widget is ready and we can render a template with template variables.

The embed code still looks similar:

```html
<div data-sqwidget="src:templates.html"></div>
```

And the source file, `templates.html` contains multiple parts, including widget css, a default template, and some controller JavaScript:

```html
<!DOCTYPE html>
<html>
    <head>
        <style>
            #cwidget {
                font-size:1.2em;
                font-family:sans-serif;
                color:#336;
            }
            #cwidget li {
                padding:0.5em;
                list-style:none;
                width:10em;
            }
            #cwidget .r {background-color:#fcc;}
            #cwidget .g {background-color:#cfc;}
            #cwidget .b {background-color:#ccf;}
            #cwidget .blk {background-color:#333; color:#fff;}
        </style>

        <script type="text/javascript">
            widget.ready( function () {
                // use a template: the document's body is the 'default'
                widget.setTemplate('default', {
                    className: "blk",
                    colour: "black"
                });
            });
        </script>
    </head>
    
    <body>
        <div id=cwidget>
            <strong>Colours</strong>
            <ul class=colours>
                <li class=r>red</li>
                <li class=g>green</li>
                <li class=b>blue</li>
                <li class={{className}}>{{colour}}</li>
            </ul>
        </div>
    </body>
</html>

```

We can add CSS specific to the widget in a `<style>` tag in the head, and add controller javascript in `<script>` tags in the head.  The body is the default template.  Let's look at this controller code in detail:

```js
            widget.ready( function () {
                // use a template: the document's body is the 'default'
                widget.setTemplate('default', {
                    className: "blk",
                    colour: "black"
                });
            });
```
Here we call the `widget.ready()` method giving it a function to call once the widget is ready.  Ready, here, means the DOM has loaded, jQuery and sqwidget are loaded, and everything is ready for the widget to do something.   Calling `widget.ready()` stops sqwidget automatically rendering the default template (the body).

So, once the widget is ready, we are calling `widget.setTemplate('default', {...})` which renders the default template -- the body -- with an object of parameters to replace template tags with. 

Typically, most widgets will call `widget.ready()` with their own function to kick off interactive elements of the widget.



