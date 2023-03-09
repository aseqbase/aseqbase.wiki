<p>Components are the suite of different technologies that allow you to create reusable custom elements — with their functionality encapsulated away from the rest of your code — and utilize them in your web apps.</p>
<p>Components tend to be smaller bundles of code, often smaller than a full class. By their name, they tend to be a component of something larger.</p>

<h3>Development</h3>
<p>The basic approach for implementing a web component generally looks something like this:</p>
<ol>
<li>Create a class derived from <code>\MiMFa\Template\ComponentBase</code> in which you specify your web component functionality, using the <a href="https://github.com/mimfa/aseqbase/wiki/Documentations">documentations</a> protocol.</li>
<li>Register your new custom element using the administration, passing it the element name to be defined, the class or function in which its functionality is specified, and optionally, what element it inherits from.</li>
<li>If required, attach a shadow DOM to the custom element to the aseqbase's github <a href="https://github.com/mimfa/aseqbase/wiki">wiki</a>. Add child elements, event listeners, etc., to the shadow DOM using regular DOM methods.</li>
<li>Use your custom element wherever you like on your page, just like you would any regular HTML element.</li>
</ol>