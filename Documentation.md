## Introduction
Before you get started with the script, there are a few things that are good to know regarding the script and some of its limitations.


### How it works
The script traverses through the DOM of the page it is loaded on. It gathers information on all the elements there, which it then uses to build a representation of the page. In other words, it does not actually take a screenshot of the page, but builds a representation of it based on the properties it reads from the DOM.

As a result, it is only able to render correctly properties that it understands, meaning there are many CSS properties which do not work.

### Limitations
All the images that the script uses need to reside under the [same origin](http://en.wikipedia.org/wiki/Same_origin_policy) for it to be able to read them without the assistance of [proxy](https://github.com/niklasvh/html2canvas-proxy). Similarly, if you have other `canvas<` elements on the page, which you have drawed cross-origin images on, they will become dirty and no longer readable by html2canvas.

Rendering external content through `frames` does not work either and will just result in a gray box.

The script uses the `canvas` element to draw the screenshot on. Most notably, Internet Explorer 8 and older do not support the `canvas` element, but with the use of <a href="http://flashcanvas.net/">FlashCanvas</a>, the script is able to create screenshots for browsers that do not natively support the `canvas` element.

The FlashCanvas requires the user to have Flash installed and enabled and limits the size of the screenshot to 2880x2880px.


## Getting Started

### Preload content
Before the script can actually parse the DOM, it needs to gather all the images on the page as well as generate any dynamically created graphics such as gradients.

To run the preload, call `Preload` function like this.

``` javascript
html2canvas.Preload( element, options );
```

#### element

The `element` variable defines what element you will be rendering, defaults to `document.body`.

#### options

The options variable is an `object` which accepts the following parameters:

<table class="table table-bordered table-striped">
<thead>
<tr>
    <th>
         option
    </th>
    <th>
         description
    </th>
    <th>
         default
    </th>
</tr>
</thead>
<tbody>
<tr>
    <td>
        <code>complete</code>
    </td>
    <td>
        <i>function</i> - Callback function which is called when Preloading is complete.
    </td>
    <td>
        <code>undefined</code>
    </td>
</tr>
<tr>
    <td>
        <code>logging</code>
    </td>
    <td>
        <i>boolean</i> - Whether to log events in the console.
    </td>
    <td>
        <code>false</code>
    </td>
</tr>
<tr>
    <td>
        <code>proxy</code>
    </td>
    <td>
        <i>string</i> - Url to the proxy which is to be used for loading cross-origin images. If left empty, cross-origin images won't be loaded.
    </td>
    <td>
        <code>undefined</code>
    </td>
</tr>
<tr>
    <td>
        <code>timeout</code>
    </td>
    <td>
        <i>integer</i> - Timeout for loading images, in milliseconds. Setting it to 0 will result in no timeout.
    </td>
    <td>
        <code>0</code>
    </td>
</tr>
</tbody>
</table>

#### returns

The preload function returns an object containing a few helper methods which can be used load more images or clean the DOM.

### Tutorials and Examples
[Taking Screenshot of Webpage (Video)](https://youtu.be/bYaZfItjCFg?list=PLbu98QxRH81IGmJ1IvjoIDKNvfXUQN0Do) <br>
[Promise Polyfill with IE (Video)](https://youtu.be/tKDrWSW7XYA?list=PLbu98QxRH81IGmJ1IvjoIDKNvfXUQN0Do)<br>
[Saving Screenshot as Image (Video)](https://youtu.be/-d2FeFiBvEo?list=PLbu98QxRH81IGmJ1IvjoIDKNvfXUQN0Do)<br>

### Parse

To be continued...