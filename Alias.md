So far we've shown you the usual way of importing bower dependencies, which is to use their relative paths, like we do for other code. For example:

```js
import core from '../bower_components/metal/src/core';
```

Having to supply the relative path to bower_components is not cool though and, besides that, it may cause problems when a module doing that is imported later as a bower dependency of another project, since the paths will change.

Knowing that, Metal.js allows the use of aliases to refer to bower dependencies. It basically allows importing dependencies by just using a prefix instead of the whole path to the bower folder location. Note that this will only work when using Metal.js's [build tools](#build-tasks) or adding a similar logic to your build process yourself (though we provide a [helper function](https://github.com/metal/metal.js/blob/master/tasks/lib/renameAlias.js) on Metal.js's npm package).

With aliases, the previous example can be rewritten like this:

```js
import core from 'bower:metal/src/core';
```