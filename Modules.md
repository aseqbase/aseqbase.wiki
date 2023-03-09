<p>In aseqbase Modules are one or some related classes, that contain one or more routines. aseqbase contains several different modules, and each module serves unique and separate important operations.</p>
<p>Module tends to refer to larger bundles. There's often a set of interfaces and the module tends to be able to stand on its own.</p>

<h3>Development</h3>
<p>The basic approach for implementing a web module generally looks something like this:</p>
<ol>
<li>Create a class derived from <code>\MiMFa\Template\TemplateBase</code> in which you specify your web module functionality, using the <a href="https://github.com/mimfa/aseqbase/wiki/Documentations">documentations</a> protocol.</li>
<li>Register your new custom element using the administration, passing it the element name to be defined, the class or function in which its functionality is specified, and optionally, what element it inherits from.</li>
<li>If required, attach a shadow DOM to the custom element to the aseqbase's GitHub <a href="https://github.com/mimfa/aseqbase/wiki">wiki</a>. Add child elements, event listeners, etc., to the shadow DOM using regular DOM methods.</li>
<li>Use your custom element wherever you like on your page, just like you would any regular HTML element.</li>
</ol>