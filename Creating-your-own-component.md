> This is a continuation from the **[Importing a third party component](https://github.com/liferay/metal.js/wiki/Importing-a-third-party-component)** guide. Make sure you understand those concepts before jumping into this.

As we mentioned before Metal.js, components are written in ES6, which means that we need a compilation process before using metal on a website.

Fortunately, Metal.js comes together with a set of gulp tasks designed to help develop with it. To use them, you'll need to install Metal.js through npm first.

```
npm install gulp metaljs
```

Once you finish that, create a `gulpfile.js` and register the tasks on this file.

```
require('metaljs')({
    buildSrc: 'main.js'
});
```