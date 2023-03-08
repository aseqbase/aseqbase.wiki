<h2>Comments Protocol</h2>
<p>It is necessary to pay attention to the following protocol for commenting in the development of modules, components, templates, libraries, etc.</p>
<ul>
	<li>
		Use @var {bool, int, float, string, array<datatype>, etc.}: to indicate the variable or constant type. other useful types can be:
		<ul>
			<li>enum-string: to indicate the legal string name for a variable</li>
			<li>class-string: to indicate the existing class name</li>
			<li>interface-string: to indicate the existing interface name</li>
			<li>lowercase-string, non-empty-string, non-empty-lowercase-string: to indicate a non-empty string, lowercased or both at once</li>
	</li>
	<li>
		Use @param datatype $paramname [description]: to indicate comments on a function parameter
	</li>
	<li>
		Use @small, @medium, and @large: to indicate the size of the input box
	</li>
	<li>
		Use @category categoryname: to specify a category to organize the documented element's package into
	</li>
	<li>
		Use @internal: to indicate the property should not be visible in the front-end
	</li>
	<li>
		Use @access {public, private, protected}: to indicate access control documentation for an element, for example, @access private prevents documentation of the following element (if enabled)
	</li>
	<li>
		Use @version versionstring [unspecified format]: to indicate the version of any element, including a page-level block
	</li>
	<li>
		Use @example /path/to/example.php [description]: to include an external example file with syntax highlighting
	</li>
	<li>
		Use @link URL [linktext]: to display a hyperlink to a URL in the documentation
	</li>
	<li>
		Use @see {file.ext, elementname, class::methodname(), class::$variablename, functionname(), function functionname}: to display a link to the documentation for an element, there can be an unlimited number of values separated by commas
	</li>
	<li>
		Use @author authorname: to indicate the author name of everything. By default, the authorname of everything is Mohammad Fathi
	</li>
	<li>
		Use @copyright copyright [information]: to document the copyright information of any element that can be documented. The default copyrights of everything are for MiMFa Development Group
	</li>
	<li>
		Use @license URL [licensename]: to display a hyperlink to a URL for a license
	</li>
</ul>	
	