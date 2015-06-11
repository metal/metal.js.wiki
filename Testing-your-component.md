> This is a continuation from the **[Transpiling and building your component](https://github.com/metal/metal.js/wiki/Transpiling-and-building-your-component)** guide. Make sure you follow those concepts before jumping into this.

## Writing tests

Besides source code files, the [Yeoman generator](https://github.com/metal/generator-metal) we used on the section about [creating your own component](https://github.com/metal/metal.js/wiki/Creating-your-own-component) also generates some files to help you write tests. It assumes you'll be using [Mocha](http://mochajs.org) and [Chai](http://chaijs.com/) for describing tests, and [Karma](http://karma-runner.github.io/0.12/index.html) as the test runner.
Since Karma is being used, you'll see that a **karma.conf.js** file was generated in your project directory, already set up for your tests. You just need to implement your test cases on the `test/<componentName>.js` generated file and use the tasks that **gulp-metal** provides for running them.

## Test Tasks

### `gulp test`
This will run all your tests once according to the configuration that is defined by the **karma.config.js** file. If the project was created via the generator, this file will already have been configured for you, and so this command will run all test files present in the **test** directory on the Chrome browser.

## `gulp test:coverage`
The same as `gulp test`, but after running the tests it will also open a coverage report on your browser.

## `gulp test:watch`
The same as `gulp test`, but instead of running the tests only once it watches for changes on source or test files and runs the tests again automatically when that happens.

## `gulp test:browsers`
The same as `gulp test`, but overrides the **browsers** configuration of **karma.config.js** to run on all these instead: Chrome, Firefox, Safari, IE9 - Win7, IE10 - Win7, IE11 - Win7. Note that you have to install the appropriate karma browser launchers for this task to work properly.

## Next steps

Now that you know how to create, build and test your own component, let's learn how to import a third-party component.

**[↪ Importing a third party component](https://github.com/metal/metal.js/wiki/Importing-a-third-party-component)**