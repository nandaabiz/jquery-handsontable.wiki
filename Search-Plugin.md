Search plugin provides an easy interface to perform data search across Handsontable.

First thing you should do, is enabling the plugin by setting the <code>search</code> option to <code>true</code>. When enabled, <code>searchPlugin</code> exposes a new method <code>query(queryStr)</code>, where <code>queryStr</code> is a string to find within the table. By default, the search is case insensitive.

###<code>query(queryStr, [callback], [queryMethod])</code> method
<code>query</code> method does 2 things. First of all, it returns an array of search results. Every element is an objects containing 3 properties:
 <ul>
     <li><code>row</code> &ndash; index of the row where the value has been found</li>
     <li><code>col</code> &ndash; index of the column where the value has been found</li>
     <li><code>data</code>&ndash; the value that has been found</li>
 </ul>
The second thing <code>query</code> dose is setting the <code>isSearchResult</code> property for each cell. If a cell is in search results, then its <code>isSearchResult</code> is set to <code>true</code>, otherwise the property is set to <code>false</code>.

All you have to do now, is use the <code>query()</code> method inside search input listener and you're done.

[See demo]()
###Search result class
By default <code>searchPlugin</code> adds <code>htSearchResult</code> class to every cell which <code>isSearchResult</code> property is <code>true</code>. You can change this class using <code>searchResultClass</code> option. 

[See demo]()

If you wish to change the result class globally (for all Handsontable instances on the page), you can use <code>Handsontable.Search.global.setDefaultSearchResultClass(className)</code> method.
###Custom <code>queryMethod</code>
The <code>queryMethod</code> is responsible for determining whether a <code>queryStr</code> matches the value stored in a cell. It takes 2 arguments: <code>queryStr</code> and <code>cellData</code>. The first is a string passed to <code>query()</code> method. The second is a value returned by <code>getDataAtCell()</code>. The <code>queryMethod</code> function should return <code>true</code> if there is a match.

The default <code>queryMethod</code> is dead simple.
```javascript
Handsontable.Search.DEFAULT_QUERY_METHOD = function (query, value) {
   if (typeof query == 'undefined' || query == null || !query.toLowerCase || query.length == 0){
    return false;
  }
   return value.toString().toLowerCase().indexOf(query.toLowerCase()) != -1;
};
```

If you want to change the <code>queryMethod</code>, use <code>queryMethod</code> option. You can also pass the <code>queryMethod</code> as the third argument of <code>query()</code> method. To change the <code>queryMethod</code> globally, use <code>Handsontable.Search.global.setDefaultQueryMethod(queryMethod)</code>.

[See demo]() 
###Custom result callback
After calling <code>queryMethod</code> <code>searchPlugin</code> calls <code>callback(instance, rowIndex, colIndex, cellData, testResult)</code> for every cell. 

Just as the <code>queryMethod</code>, you can override this callback globally, using <code>Handsontable.Search.global.setDefaultCallback()</code>, you can set different callbacks for particular Handsontable instances using <code>callback</code> option, or pass the <code>callback</code> as the second argument of <code>query()</code> method.

The default <code>callback</code> is responsible for setting the <code>isSearchResult</code> property, so if you want to preserve this functionality, be sure to invoke <code>Handsontable.Search.DEFAULT_CALLBACK</code> inside your custom <code>callback</code>.

```javascript
 Handsontable.Search.DEFAULT_CALLBACK = function (instance, row, col, data, testResult) {
   instance.getCellMeta(row, col).isSearchResult = testResult;
 };
```

[See demo]()