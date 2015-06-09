Metal.js was built from the first with performance in mind. We've run performance tests to compare it with other libraries and got really good results that show the benefits of using it.

In one of the tests we made, we built a simple list widget on three different libraries: Metal.js, YUI and React. We then measured the time it took to render those widgets with 1000 items each on three different situations:

* **First Render** - Creating and rendering the list for the first time, on a blank element.
* **Decorate** - Creating and decorating a list that was previously rendered on the DOM.
* **Update** - Changing the contents of the first item of the list, causing a rerender.

The chart below shows the results we obtained on Safari:

![Performance Test - List](https://chart.googleapis.com/chart?cht=bvg&chd=t:7,12,7|9,63.5,54.4|11,12,12&chds=0,65&chs=500x200&chl=First%20Render|Decorate|Update&chco=4285F4,DB4437,F4B400&chbh=r,0.25,1.5&chdl=Metal|YUI|React&chxt=x,y,y&chxl=2:|%28ms%29|&chxr=1,0,65,10&chxp=2,50&chtt=Performance%20Test%20-%20List)

In this previous test, the list widget was built on all three libraries as a single component that renders each list item itself. We also did another similar test, with a list widget that was built using [nested components](#nested-components) instead, on which the list component renders other components that represent list items. Since YUI doesn't have this concept of nested components, this test was only done for Metal.js and React.

Once again, the chart below shows the results we obtained on Safari:

![Performance Test - List](https://chart.googleapis.com/chart?cht=bvg&chd=t:45,50,9|35,13,13.6&chds=0,50&chs=500x200&chl=First%20Render|Decorate|Update&chco=4285F4,F4B400&chbh=r,0.25,1.5&chdl=Metal|React&chxt=x,y,y&chxl=2:|%28ms%29|&chxr=1,0,50,10&chxp=2,50&chtt=Performance%20Test%20-%20List%20with%20nested%20components)