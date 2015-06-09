> This is a continuation from the **[Transpiling and building your component](https://github.com/liferay/metal.js/wiki/Transpiling-and-building-your-component)** guide. Make sure you understand those concepts before jumping into this.

There are now more libraries and frameworks available for front-end development than ever before. It's not uncommon to have five or more of these libraries involved in a single project. But keeping track of all these libraries and making sure they're up-to-date can be tricky. To solve this we can use Bower, a package manager that makes it easy to manage all your application's front-end dependencies.

In this guide you are going to learn how to get up and running with Bower. You'll start by installing the Bower command-line utility and then go on to learn about the various commands that are available for managing metal components.

Lets get started!

## Installing Bower

Bower can be installed using npm, the Node package manager. If you don't already have npm installed, head over to the Node.js website and download the relevant copy of Node.js for your system. The npm program is included with the install of Node.js.

Once you have npm installed, open up your terminal and enter the following command:

```
npm install -g bower
```

This will install Bower globally on your system.

Now that you have Bower installed, we can start looking at the commands that are used to manage packages.

## Finding components

There are two different ways that you can find Bower packages. Either using the online component directory, or using the command line utility.

To search for packages on the command line you use the search command. This should be followed by your search query.

```
bower search <query>
```

For example to search for packages that contain the word ‘metal’ you could do the following:

```
bower search metal
```

This command would return a whole bunch of results, some of which are displayed in the snippet below.

```
Search results:

    metaljs git://github.com/liferay/metal.git
    metal-position git://github.com/eduardolundgren/metal-position.git
    metal-promise git://github.com/eduardolundgren/metal-promise.git
```

Each result displays the name of the package and a Git endpoint. You will need either the name or Git endpoint to install a package.

## Installing components

To add a new Bower package to your project you use the install command. This should be passed the name of the package you wish to install.

```
bower install <package>
```

In this example, we're going to install the `metal-position` component.

```
bower install metal-position
```

Installed packages will be placed in a `bower_components` directory. This is created in the folder which the bower program was executed. 

* `bower_components`
	* `metaljs`
	* `metal-position`
	
You can change this destination using the configuration options in a `.bowerrc` file.

## Importing a component

With the code already available, let's create a `main.js` file that will import the `metal-position` module.

```
import position from 'bower:metal-position/src/position';
```

This means that you can now call any function from that module, in this example we'll get the viewport height.

```
var viewportHeight = position.getClientHeight(window);

console.log(viewportHeight);
```

Metal components are written in ES6 (a.k.a ECMAScript 2015), so you can also use ES6 on your code like we did on the example. Since ES6 isn't fully implemented on browsers yet though, either a polyfill or a build process is necessary before using Metal on a website.

## Next steps

Now that you know how to import a metal component, let's see how to transpile and use it in your application.

**[↪ Using a metal component](https://github.com/liferay/metal.js/wiki/Transpiling-and-using-a-component)**