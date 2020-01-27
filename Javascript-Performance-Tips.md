This page contains list of performance tips important from the perspective of building a DOM-heavy grid editor.

## JavaScript

### Converting numbers: always use `parseInt(num, 10)`

Convert `"16"` to number: http://jsperf.com/number-vs-parseint-vs-plus/26  
Convert `"16px"` to number: http://jsperf.com/number-vs-parseint-vs-plus/25 

*Handsontable 0.8.15 does not follow this yet*

### Cascading configuration options: use `prototype` rather than `$.extend`

This technique cannot be applied everywhere, but is a great candidate for Handsontable cascading settings pattern (Constructor `options` -> `columns` -> `cells` -> `cellProperties`).

See: http://jsperf.com/extending-settings

### Custom functions can be faster than native (for example `forEach`)

According to tests ran at JSPerf, MDN shim of `forEach` can be up to 5 times faster than the native
implementation.

See: http://jsperf.com/native-vs-implmented-0/5

### `forEach` and `filter` are MUCH slower than `for`

`for` can be 10 times faster than a `forEach`.

See: http://jsperf.com/for-vs-foreach/49

### `call` is faster than `apply`

See http://jsperf.com/function-calls-direct-vs-apply-vs-call-vs-bind/33

### Instead of using `for` you can choose predefined helpers defined in `src/helpers/*`

 - Loops for arrays: `arrayEach(array, callback);`
 - Loops for objects: `objectEach(object, callback);`
 - Loops for range: `rangeEach(from, to, callback);`


## DOM

### Emptying nodes: always prefer `removeNode()` over `innerHTML = ''`

See: http://jsperf.com/jquery-html-vs-empty-vs-innerhtml/9

*Handsontable 0.8.15 does not follow this yet*

### Search for ID or by tag: prefer `getElementById` or `getElementsByTagName`

See: http://jsperf.com/id-vs-getelementbyid/3

*Handsontable 0.8.15 does not follow this yet*

### Get first element using DOM (`getElementsByTagName('span')[0]` or `firstChild`)

See: http://jsperf.com/jquery-first-vs-first2/10

*Handsontable 0.8.15 does not follow this yet*

### Create text elements: `createTextNode` can be many times faster than `innerHTML`

See: http://jsperf.com/creating-text-node/3

Problem is that `createTextNode` does not allow HTML entities, so you have to escape them to [Unicode escape sequences](https://developer.mozilla.org/en/docs/JavaScript/Guide/Values,_variables,_and_literals#Unicode_escape_sequences). More info on [Stack Overflow](http://stackoverflow.com/questions/513112/setting-nodevalue-of-text-node-in-javascript-when-string-contains-html-entities). For escape sequences cheatsheet, refer to [JavaScript language advanced Tips & Tricks](https://code.google.com/p/jslibs/wiki/JavascriptTips)

*Handsontable 0.8.16 does not follow this yet*

### Check if element has child nodes: `if (DIV.firstChild)`

See: http://jsperf.com/empty-node-if-needed

*Handsontable 0.8.16 does not follow this yet*

## CSS

### Change style by caching `var style = element.style`:

See: http://jsperf.com/change-css-in-many-ways

*Handsontable 0.8.15 does not follow this yet*

## Sources

- [Let's make the web jank-free](http://jankfree.com/)
- [The DOM isn’t slow, you are](http://blog.korynunn.com/javascript/the-dom-isnt-slow-you-are/)
- [Scrolling Performance](http://www.html5rocks.com/en/tutorials/speed/scrolling/)
- [Profiling Long Paint Times with DevTools' Continuous Painting Mode](http://updates.html5rocks.com/2013/02/Profiling-Long-Paint-Times-with-DevTools-Continuous-Painting-Mode)
- [SuperheroJS](http://superherojs.com/)
- [Gone In 60 Frames Per Second: A Pinterest Paint Performance Case Study](http://www.smashingmagazine.com/2013/06/10/pinterest-paint-performance-case-study/)
- [Effectively Managing Memory at Gmail scale](http://www.html5rocks.com/en/tutorials/memory/effectivemanagement/)