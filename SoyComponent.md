This section will explain how to build rich widgets on Metal.js, by taking advantage of the **SoyComponent** class. By using SoyComponent, you'll be able to easily separate business logic from rendering logic, as it provides an integration with [soy templates](http://developers.google.com/closure/templates).

Building a widget with SoyComponent is simple, you just need to create two files: one with your soy templates, and the other with your JavaScript logic.

So, for example, let's say we want to create a widget called **MyWidget**, that has a body and a footer with content. The JavaScript file would look like this:

```js
import SoyComponent from '../bower_components/metal/src/soy/SoyComponent';
import from './myWidget.soy.js';

class MyWidget extends SoyComponent {
	constructor(opt_config) {
		super(opt_config);
	}
}

MyWidget.ATTRS = {
	bodyContent: {
		value: 'Initial body content.'
	},
	footerContent: {
		value: SoyComponent.sanitizeHtml('<footer>Initial footer content.</footer>')
	}
};
```

This file just defines a class named MyWidget, makes it extend from SoyComponent, imports the compiled soy templates and defines two [attributes](#attribute). Note that html strings need to be properly sanitized, otherwise they will be escaped by default before rendering.

Now we just need a soy file for MyWidget's rendering logic. It would look like this:

```
{namespace Templates.MyWidget}

/**
 * This renders the component's whole content.
 * @param elementClasses
 * @param id
 */
{template .content}
  <div id="{$id}" class="{$elementClasses}">
    {call .body data="all" /}
    {call .footer data="all" /}
  </div>
{/template}

/**
 * This renders the body part of the component.
 * @param bodyContent
 * @param id
 */
{template .body}
  <div id="{$id}-body">
    <p>{$bodyContent}</p>
  </div>
{/template}

/**
 * This renders the footer part of the component.
 * @param footerContent
 * @param id
 */
{template .footer}
  <div id="{$id}-footer">
    <footer>{$footerContent}</footer>
  </div>
{/template}
```

Looking at that you can see that it's just a basic soy file that defines some templates. For this soy file to work well with SoyComponent its namespace just needs to be in the format: `Templates.{name of widget}`.

Note that, on the soy file, we have divided the main template into subtemplates, one for the body content and one for the footer. This is not necessary, but can be really helpful, as SoyComponent will handle these as special parts of the widget, automatically rerendering them when one of the attributes listed as params of a template changes. In MyWidget's case this means that whenever the value of the `bodyContent` attribute is changed, the `body` template will be called, and that part of the widget will be updated, even though there is no JavaScript code on MyWidget to handle this logic. The same goes for the `footerContent` attribute and the `footer` template.

SoyComponent's logic for updating the widget's contents automatically is very smart, so it won't cause a rerender unless it's necessary. So if a change causes a template to be called again, but the resulting HTML from the template is the same that was rendered for the last time, it will be ignored. This is done by compressing and caching the hash code of a template's results when it's called, and later using it to compare with new results to decide if a new content should be rendered or not.

Finally, to render an instance of MyWidget, just call `render`, passing any attribute values that you want to initialize:

```js
new MyWidget({headerContent: 'My Header'}).render(parentElement);
```

For a more complete and working example, take a look at the [metal-boilerplate](https://github.com/metal/metal-boilerplate) repo. Among other things, it lists all optional lifecycle functions that can be implemented for SoyComponent.