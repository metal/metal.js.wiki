> This is a continuation from the **[Transpiling and building your component](https://github.com/liferay/metal.js/wiki/Transpiling-and-building-your-component)** guide. Make sure you understand those concepts before jumping into this.

As we mentioned before, Metal.js components are written in ES6, which means that we need a transpiling process before using it on a website.

## Installing build tools

Fortunately, Metal.js comes together with a set of gulp tasks designed to help you develop with it. To use them, you'll need to install Metal.js through npm first.

```
npm install gulp metaljs
```

These packages will be placed in a `node_modules` directory, which are created in the folder which the npm command was executed.

## Configuring build process

Now, let's create a `gulpfile.js` and fill it with some configurations.

```
require('metaljs')({
    buildSrc: 'main.js'
});
```

This will import all our gulp tasks and set the source file to `main.js`. Other configuration options are available for this command, check the [full list here](https://github.com/liferay/metal.js#gulp-buildglobals).

## Building a component

Finally, by running a single command-line, we can transpile our ES6 code to ES5, bundle all modules into a single file and publish it to global variables.

```
gulp build:globals
```

For a faster development cycle, you can also watch for changes on the source files.

```
gulp watch:globals
```

Both commands will generate a `build` folder containing a `metal.js` file.

Load that file in your HTML and have fun!

## Next steps

Now that you know how to transpile and use a metal component, let's learn how to create your own.

**[↪ Creating your own component](https://github.com/liferay/metal.js/wiki/Creating-your-own-component)**