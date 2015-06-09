There are many different ways to create a new component using Metal.js. You can use **SoyComponent**, or extend directly from **Component**, or even build your own component abstraction on top of those and use it instead. You can build the ES6 code using babel, traceur or any other transpiler. You can test using karma, jasmine or any other test framework, and can use any directory structure for your project. To sum it up, you can customize everything to your own needs. The world is your oyster.

This guide will focus on a quick and easy way to get started with Metal.js, using **SoyComponent** as the component base class and **generator-metal** for the project structure and workflow.

## Dependencies

* For importing the source code you'll need [Bower](http://bower.io/).
* For build tooling, you'll need [Node.js](https://nodejs.org/download/) v0.10 or newer.
* For Soy templates compilation, you'll need Java SDK v1.7 or newer.

## Creating project directory

We've built a [Yeoman generator](https://www.npmjs.com/package/generator-metal) for creating the initial project structure together with some useful dependencies. To use it:

1. Install Yeoman and generator-metal through `[sudo] npm i -g yo generator-metal`
2. Open the folder that you want to use on your terminal and type `yo metal`
3. Answer the generator prompts
4. Wait for the generator to finish fetching dependencies

In the end you'll get a project structure that is similar to this:

```
├── README.md
├── bower.json
├── bower_components
├── demos
│   └── index.html
├── gulpfile.js
├── karma.conf.js
├── node_modules
├── package.json
├── src
│   ├── MyComponent.js
│   ├── MyComponent.soy
│   └── myComponent.scss
└── test
    └── MyComponent.js
```

Building your component is now just a matter of adding code to the correct files:
* `src/MyComponent.js` - Main JavaScript logic
* `src/MyComponent.soy`- Soy templates
* `src/myComponent.scss` - CSS rules
* `test/MyComponent.js` - Test cases
* `demos/index.js` - Demo

## Using SoyComponent

This section will explain how to build rich widgets on Metal.js, by taking advantage of the **SoyComponent** class. By using SoyComponent, you'll be able to easily separate business logic from rendering logic, as it provides an integration with [soy templates](http://developers.google.com/closure/templates).

So, for example, let's say we want to create a component called **MyComponent**, that has a body and a footer with content. The JavaScript file (`src/MyComponent.js`) would look like this:

```js
import ComponentRegister from '../bower_components/metal/src/component/ComponentRegister';
import SoyComponent from '../bower_components/metal/src/soy/SoyComponent';
import from './MyComponent.soy';

class MyComponent extends SoyComponent {
	constructor(opt_config) {
		super(opt_config);
	}
}

MyComponent.ATTRS = {
	bodyContent: {
		value: 'Initial body content.'
	},
	footerContent: {
		value: SoyComponent.sanitizeHtml('<footer>Initial footer content.</footer>')
	}
};

ComponentRegister.register('MyComponent', MyComponent);
```

This file just defines a class named MyComponent, makes it extend from SoyComponent, imports the compiled soy templates and defines two attributes. Note that html strings need to be properly sanitized, otherwise they will be escaped by default before rendering.

Now we just need a soy file for MyComponent rendering logic. It would look like this:

```
{namespace Templates.MyComponent}

/**
 * This renders the component's whole content.
 */
{template .content}
	{delcall MyComponent.body data="all" /}
	{delcall MyComponent.footer data="all" /}
{/template}

/**
 * This renders the body part of the component.
 * @param bodyContent
 */
{template .body}
	<p>{$bodyContent}</p>
{/template}

/**
 * This renders the footer part of the component.
 * @param footerContent
 */
{template .footer}
	<footer>{$footerContent}</footer>
{/template}
```

Looking at that you can see that it's just a basic soy file that defines some templates. For this soy file to work well with SoyComponent its namespace just needs to be in the format: `Templates.{name of component}`.

Note that, on the soy file, we have divided the main template into subtemplates, one for the body content and one for the footer. This is not necessary, but can be really helpful, as SoyComponent will handle these as special parts of the widget, automatically rerendering them when one of the attributes listed as params of a template changes. In MyComponent's case this means that whenever the value of the `bodyContent` attribute is changed, the `body` template will be called, and that part of the widget will be updated, even though there is no JavaScript code on MyComponent to handle this logic. The same goes for the `footerContent` attribute and the `footer` template.

SoyComponent's logic for updating the component's contents automatically is very smart, so it won't cause a rerender unless it's necessary. So if a change causes a template to be called again, but the resulting HTML from the template is the same that was rendered for the last time, it will be ignored. This is done by compressing and caching the hash code of a template's results when it's called, and later using it to compare with new results to decide if a new content should be rendered or not.

Finally, to render an instance of MyComponent, just call `render`, passing any attribute values that you want to initialize:

```js
new MyComponent({headerContent: 'My Header'}).render(parentElement);
```

## Build task
Since Metal.js components are written in ES6, you'll need some kind of transpiler to use it on a real browser. When creating a component through **generator-metal** though you'll also have access to build tasks capable of doing that for you, using the build format you choose during the generator's prompts. To use it just run `gulp build`. The built files will be located at the `build` folder. To test them, a good idea is to implement a demo in the generated `demo/index.html` file. It already takes care of including the files you need, so you just need to use your component and check that it works.

## Next steps

Now that you know how to create your own components, let's learn how to import and use third-party components on your code.

**[↪ Importing a third-party component](https://github.com/metal/metal.js/wiki/Importing-a-third-party-component)**