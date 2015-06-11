> This is a continuation from the **[Creating your own component](https://github.com/metal/metal.js/wiki/Creating-your-own-component)** guide. Make sure you follow those concepts before jumping into this.

As we mentioned before, Metal.js components are written in ES6, which means that we need a transpiling process before using it on a website.
If you've followed the previous guide on how to create a component though, you'll already have access to multiple [gulp](http://gulpjs.com/) tasks that enable you to achieve this. Those tasks are added to your project by [gulp-metal](https://www.npmjs.com/package/gulp-metal), which is automatically included by **generator-metal**. **gulp-metal** provides tasks for many different purposes, but this guide will focus on the tasks related to building your project.

## gulp-metal
To run **gulp-metal** tasks you'll need to have **gulp** installed first. Just run:

```
[sudo] npm i -g gulp
```

To run a task, just call gulp with the task name. To run a task named **foo** for example you'd just need to do:

```
gulp foo
```

All tasks can be configured by going to the generated file called `gulpfile.js` on your project and passing different options to the `metal.registerTasks` function. The main build tasks and their options will be explained in more details below.

## Build Tasks

### `gulp build`
This will transpile your source code and build it to the format of your choice. If you created your project through **generator-metal**, then this will be automatically configured to build to the format that was selected during the generator prompts.

You can still change the format you want to use after the project already exists though, you just need to pass the names of the build tasks you want to use as default to the `mainBuildJsTasks` option on your `gulpfile.js`. For example, if you wanted to start using the amd format you can do it like this:

```js
metal.registerTasks({
  ... // Other options
  mainBuildJsTasks: ['build:amd']
});
```
Besides transpiling ES6, the build task also handles soy and sass compilation for you. Built files are outputted to the `build` folder.

### `gulp watch`
After running this task, any change you make to a js, soy or css file will trigger the build task automatically, so you don't have to keep doing this manually by yourself.

### `gulp soy`
This handles only the soy compilation part of the build task. It's automatically called by `gulp build`.

### `gulp css`
This handles only the css part of the build task. It's automatically called by `gulp build`.

### `gulp build:globals`
This handles just the transpiling of ES6 modules to the globals format, meaning that all exported modules are exposed as global variables. This is the default value of the `mainBuildJsTasks` option, and so is the run called by `gulp build` if the option is not set to something else.

### `gulp build:amd`
This handles just the transpiling of ES6 modules to the [AMD](http://requirejs.org/docs/whyamd.html) format. It can be automatically called by `gulp build` if the `mainBuildJsTasks` option is set to it.

### `gulp build:jquery`
This handles just the transpiling of ES6 modules to [jQuery plugins](https://learn.jquery.com/plugins). It can be automatically called by `gulp build` if the `mainBuildJsTasks` option is set to it.

## Next steps

Now that you know how to transpile and use a metal component, let's learn how to import a third-party component.

**[↪ Importing a third party component](https://github.com/metal/metal.js/wiki/Importing-a-third-party-component)**