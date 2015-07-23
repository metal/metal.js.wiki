There are many different ways to create a new component using Metal.js. You can use **SoyComponent**, or extend directly from **Component**, or even build your own component abstraction on top of those and use it instead. You can build the ES6 code using babel, traceur or any other transpiler. You can test using karma, jasmine or any other test framework, and can use any directory structure for your project. To sum it up, you can customize everything to your own needs. The world is your oyster.

This guide will focus on a quick and easy way to get started with Metal.js, using **SoyComponent** as the component base class and **generator-metal** for the project structure and workflow.

## Dependencies

* For importing the source code you'll need [Bower](http://bower.io/).
* For build tooling, you'll need [Node.js](https://nodejs.org/download/) v0.10 or newer.
* For Soy templates compilation, you'll need Java SDK v1.7 or newer.

## Creating the project structure

We've built a [Yeoman generator](https://www.npmjs.com/package/generator-metal) for creating the initial project structure together with some useful dependencies. To use it:

1. Install Yeoman and generator-metal through `[sudo] npm i -g yo generator-metal`
2. Open the folder that you want to use on your terminal and type `yo metal`
3. Answer the generator prompts
4. Wait for the generator to finish fetching dependencies

So, for example, let's say you've decided to name your component **MyComponent**. After those steps you'll get a directory tree similar to this:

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

## SoyComponent

Now we can actually start to code our new component. We'll be using the **SoyComponent** class, which enables you to easily separate business logic from rendering logic, as it provides an integration with [soy templates](http://developers.google.com/closure/templates).

So, for example, let's say that **MyComponent** should have a body and a footer with content. The JavaScript file (`src/MyComponent.js`) would look like this:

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

For a cleaner way of importing third-party dependencies like Metal.js, take a look at the [Alias](http://github.com/metal/metal.js/wiki/Alias) guide.

## Attributes

But what are attributes? They're basically a way to better define and control your component's state.

If you're familiar with [YUI](http://yuilibrary.com/), you may recognize this feature and notice that it's very similar to how attributes are defined there. You basically just need to list all attributes you'll be using on the ATTRS static variable, and provide their configuration options, like initial value and validator. For a list of all valid options, take a look at Attribute's [docs](https://github.com/metal/metal.js/blob/master/src/attribute/Attribute.js#L45).

Your component's constructor can receive a configuration object with initial values to use for its attributes. You can access or change an object's attributes in the same way you'd access or change any object property.

```js
var comp = new MyComponent({bodyContent: 'foo'});
console.log(comp.bodyContent); // Prints 'foo'

comp.bodyContent = 'bar';
console.log(comp.bodyContent); // Prints 'bar'
```

You can also track attribute value changes by listening to the appropriate event.

```js
comp.on('bodyContentChanged', function(event) {
	// event.prevVal has the previous value.
	// event.newVal has the new value.
});
```

To see all features of the **Attribute class** (which **SoyComponent** extends), take a look at its [unit tests](https://github.com/metal/metal.js/blob/master/test/src/attribute/Attribute.js).

## Soy

Now we just need a soy file for MyComponent's rendering logic. It would look like this:

```
{namespace Templates.MyComponent}

/**
 * This renders the component's whole content.
 */
{template .content}
  {call .body data="all" /}
  {call .footer data="all" /}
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

It's also important to know that each of the parts of your component that are defined by templates will be automatically wrapped in another element when rendered. These wrapper elements are used by Metal.js to quickly find the parts of the component that need to be updated when attributes change. If you need your templates to render correctly on their own though (through Java for example), or if you want to customize this wrapper element, you can overwrite it in your template. For more details and instructions on how to do this, visit the section about [overwriting template elements](http://github.com/metal/metal.js/wiki/Overwriting-template-elements).

Finally, to render an instance of MyComponent, just call `render`, passing any attribute values that you want to initialize:

```js
new MyComponent({headerContent: 'My Header'}).render(parentElement);
```

## Next steps

Now that you know how to create your own components, let's learn how to transpile the ES6 code and build its modules to a desired format.

**[↪ Transpiling and building your component](http://github.com/metal/metal.js/wiki/Transpiling-and-building-your-component)**