<p>A suite of different technologies allows you to create reusable custom elements — with their functionality encapsulated away from the rest of your code — and utilize them in your web apps.
Components on the other hand tend to be smaller bundles of code, often smaller than a full class. By their name, they tend to be a component of something larger.</p>

<h3>Development</h3>
<p>The basic approach for implementing a web component generally looks something like this:</p>
<ol>
<li>Create a class in which you specify your web component functionality, using the <a href="https://github.com/mimfa/aseqbase/wiki/Documentations">documentation</a> protocol.</li>
<li>Register your new custom element using the [CustomElementRegistry.define()](https://developer.mozilla.org/en-US/docs/Web/API/CustomElementRegistry/define) method, passing it the element name to be defined, the class or function in which its functionality is specified, and optionally, what element it inherits from.</li>
<li>If required, attach a shadow DOM to the custom element using [Element.attachShadow()](https://developer.mozilla.org/en-US/docs/Web/API/Element/attachShadow) method. Add child elements, event listeners, etc., to the shadow DOM using regular DOM methods.</li>
<li>If required, define an HTML template using [<template>](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/template) and [<slot>](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/slot). Again use regular DOM methods to clone the template and attach it to your shadow DOM.</li>
<li>Use your custom element wherever you like on your page, just like you would any regular HTML element.</li>
</ol>