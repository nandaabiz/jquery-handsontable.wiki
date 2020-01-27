### **NOTICE: This document can be out of date. Since Handsontable 0.15.0 documentation was moved  to [docs.handsontable.com](http://docs.handsontable.com).**

Handsontable events are the common interface that function in 2 ways: as **callbacks** and as **plugin hooks**.

Using events as callbacks (better example on pages [Callbacks](http://handsontable.com/demo/callbacks.html) and [Ajax](http://handsontable.com/demo/ajax.html)):

```javascript
var exampleContainer = document.getElementById('example1');
var hot = new Handsontable(exampleContainer, {
  afterChange: function(changes, source) {
    ajax({
      url: "save.php",
      data: change
    });
  }
});
```

_Note, for the use of our ajax demos we use a small helper function to send the ajax requests. If you'd like to check it out, see [the sample.js file](https://github.com/handsontable/handsontable/blob/master/demo/js/samples.js#L56-L81)_

Using events as plugin hooks:

```javascript
var exampleContainer1 = document.getElementById('example1');
var hot1 = new Handsontable(exampleContainer1, {
  'myPlugin': true
});

var exampleContainer2 = document.getElementById('example2');
var hot2 = new Handsontable(exampleContainer2, {
  'myPlugin': false
});

//global hook
Handsontable.hooks.add('afterChange', function() {
  if(this.getSettings().myPlugin) {
    //function body - will only run in #example1
  }  
});

//local hook (has same effect as a callback)
hot2.addHook('afterChange', function() {
  //function body - will only run in #example2
});
```

## Events available in 0.11
<dl>


<dt>afterChange (<code>changes: Array</code>, <code>source: String</code>)</dt>
<dd>Callback fired after one or more cells is changed. Its main use case is to save the input. Parameters:
  <ul>
    <li><code>changes</code> is a 2D array containing information about each of the edited cells <code>[ [row, prop,
      oldVal, newVal], ... ]</code>.
    </li>
    <li><code>source</code> is one of the strings: <code>"alter"</code>, <code>"empty"</code>, <code>"edit"</code>,
      <code>"populateFromArray"</code>, <code>"loadData"</code>, <code>"autofill"</code>, <code>"paste"</code>.
    </li>
  </ul>
  <b>Note:</b> for performance reasons, the <code>changes</code> array is null for <code>"loadData"</code> source.
</dd>

<dt>afterCellMetaReset ()</dt>
<dd>
  Callback fired after reset cell's meta
  <br>
  <small>version added: 0.11</small>
</dd>

<dt>afterColumnMove (<code>oldIndex: Number</code>, <code>newIndex: Number</code>)</dt>
<dd>Callback is fired after the column order is manually changed by user.</dd>

<dt>afterColumnSort (<code>column: Number</code>, <code>order: Boolean</code>)</dt>
<dd>Callback fired after sorting the table. The <code>column</code> argument is a relative (displayed) index of a column
  that is about to be sorted. To get the absolute column index, just add the current column offset. You can get the
  offset by using <code>colOffset()</code> method.
</dd>

<dt>afterColumnResize (<code>col: Number</code>, <code>size: Number</code>)</dt>
<dd>Callback is fired after the column width is manually changed by user.</dd>

<dt>afterCopyLimit (<code>selectedRowsCount: Number</code>, <code>selectedColsCount: Number</code>, <code>copyRowsLimit:
  Number</code>, <code>copyColsLimit: Number</code>)
</dt>
<dd>Callback fired if <code>copyRowsLimit</code> or <code>copyColumnsLimit</code> was reached.</dd>

<dt>afterCreateCol (<code>index: Number</code>, <code>amount: Number</code>)</dt>
<dd>Callback is fired when a new column is created.
  <ul>
    <li><code>index</code> represents the index of first newly created column in the data source array.</li>
    <li><code>amount</code> number of newly created columns in the data source array.</li>
  </ul>
</dd>

<dt>afterCreateRow (<code>index: Number</code>, <code>amount: Number</code>)</dt>
<dd>Callback is fired when a new row is created.
  <ul>
    <li><code>index</code> represents the index of first newly created row in the data source array.</li>
    <li><code>amount</code> number of newly created rows in the data source array.</li>
  </ul>
</dd>

<dt>afterDeselect ()</dt>
<dd>Event called when current cell is deselected.</dd>

<dt>afterDestroy ()</dt>
<dd>Callback fired after destroing Handsontable instance.</dd>

<dt>afterGetCellMeta (<code>row: Number</code>, <code>col: Number</code>, <code>cellProperties: Object</code>)</dt>
<dd>Callback fired after getting cell settings.</dd>

<dt>afterGetColHeader (<code>col: Number</code>, <code>TH: DOM Node</code>)</dt>
<dd>Callback fired after getting info about column header.</dd>

<dt>afterGetColWidth (<code>col: Number</code>, <code>response: Object</code>)</dt>
<dd>Callback fired after calculating column width.</dd>

<dt>afterInit ()</dt>
<dd>Callback fired after Handsontable instance is initiated.</dd>

<dt>afterLoadData ()</dt>
<dd>Callback fired after new data is loaded (by <code>loadData</code> method) into the data source array.</dd>

<dt>afterOnCellCornerMouseDown (event)</dt>
<dd>
  Callback fired after
  <br>
  <small>version added: 0.11</small>
</dd>

<dt>afterOnCellMouseDown (<code>event: Object</code>, <code>coords: Object</code>, <code>TD: Object</code>)</dt>
<dd>
  Callback fired after clicking on a cell or row/column header.
  <br>In case the row/column header was clicked, the index is negative. For example clicking on the row header of cell
  (0, 0) results with <code>afterOnCellMouseDown</code> called with coords <code>{row: 0, col: -1}</code>.
  <br>
  <small>version added: 0.11</small>
</dd>

<dt>afterOnCellMouseOver (<code>event: Object</code>, <code>coords: Object</code>, <code>TD: Object</code>)</dt>
<dd>
  Callback fired after hovering a cell or row/column header with the mouse cursor.
  <br>In case the row/column header was hovered, the index is negative. For example clicking on the row header of cell
  (0, 0) results with <code>afterOnCellMouseOver</code> called with coords <code>{row: 0, col: -1}</code>.
  <br>
  <small>version added: 0.11</small>
</dd>

<dt>afterRemoveCol (<code>index: Number</code>, <code>amount: Number</code>)</dt>
<dd>Callback is fired when one or more columns are removed. Parameters:
  <ul>
    <li><code>index</code> is an index of starter column.</li>
    <li><code>amount</code> is an anount of removed columns.</li>
  </ul>
</dd>

<dt>afterRemoveRow (<code>index: Number</code>, <code>amount: Number</code>)</dt>
<dd>Callback is fired when one or more rows are removed. Parameters:
  <ul>
    <li><code>index</code> is an index of starter row.</li>
    <li><code>amount</code> is an anount of removed rows.</li>
  </ul>
</dd>

<dt>afterRender (<code>isForced: Boolean</code>)</dt>
<dd>Callback fired after Handsontable table is rendered. Parameters:
  <ul>
    <li><code>isForced</code> is <code>true</code> if rendering was triggered by a change of settings or data; or <code>false</code>
      if rendering was triggered by scrolling or moving selection.
    </li>
  </ul>
</dd>

<dt>afterRenderer (<code>TD: Object</code>, <code>row: Number</code>, <code>col: Number</code>, <code>prop:
  String</code>, <code>value: String</code>, <code>cellProperties: Object</code>)
</dt>
<dd>
  <br>
  <small>version added: 0.11</small>
</dd>

<dt>afterRowMove (<code>oldIndex: Number</code>, <code>newIndex: Number</code>)</dt>
<dd>Callback is fired after the row order is manually changed by user.
  <br>
  <small>version added: 0.11</small></dd>

<dt>afterRowResize (<code>col: Number</code>, <code>size: Number</code>)</dt>
<dd>Callback is fired after the row height is manually changed by user.
  <br>
  <small>version added: 0.11</small></dd>

<dt>afterScrollVertically ()</dt>
<dd>
  <br>
  <small>version added: 0.11</small>
</dd>

<dt>afterScrollHorizontally ()</dt>
<dd>
  <br>
  <small>version added: 0.11</small>
</dd>

<dt>afterSelection (<code>r: Number</code>, <code>c: Number</code>, <code>r2: Number</code>, <code>c2: Number</code>)
</dt>
<dd>Callback fired while one or more cells are being selected (on mouse move). Parameters:
  <ul>
    <li><code>r</code> selection start row</li>
    <li><code>c</code> selection start column</li>
    <li><code>r2</code> selection end row</li>
    <li><code>c2</code> selection end column</li>
  </ul>
</dd>

<dt>afterSelectionByProp (<code>r: Number</code>, <code>p: String</code>, <code>r2: Number</code>, <code>p2:
  String</code>)
</dt>
<dd>The same as above, but data source object property name is used instead of the column number</dd>

<dt>afterSelectionEnd (<code>r: Number</code>, <code>c: Number</code>, <code>r2: Number</code>, <code>c2: Number</code>)
</dt>
<dd>Callback fired after one or more cells are selected (on mouse up). Parameters:
  <ul>
    <li><code>r</code> selection start row</li>
    <li><code>c</code> selection start column</li>
    <li><code>r2</code> selection end row</li>
    <li><code>c2</code> selection end column</li>
  </ul>
</dd>

<dt>afterSelectionEndByProp (<code>r: Number</code>, <code>p: String</code>, <code>r2: Number</code>, <code>p2:
  String</code>)
</dt>
<dd>The same as above, but data source object property name is used instead of the column number</dd>

<dt>afterSetCellMeta(<code>row: Number</code>, <code>col: Number</code>, <code>key: String</code>, <code>value: *</code>)</dt>
<dd>
  Called after cell meta was changed, e.g. using the context menu.<br>
  <small>version added: 0.11.0</small>
</dd>

<dt>afterUpdateSettings ()</dt>
<dd></dd>

<dt>afterValidate (<code>isValid: Boolean</code>, <code>value: Mixed</code>, <code>row: Number</code>,
  <code>prop: String</code>, <code>source: String</code>)
</dt>
<dd>A plugin hook executed after validator function, only if validator function is defined. Validation result is the
  first parameter. This can be used to determinate if validation passed successfully or not. <b>You can cancel current
    change by returning false.</b>
  <br>
  <small>version added: 0.9.5</small>
</dd>

<dt>beforeAutofill (<code>start: Object</code>, <code>end: Object</code>, <code>data: Array</code>)</dt>
<dd>
  <ul>
    <li><code>start</code> is an object containing information about first filled cell: <code>{ row : 2, col : 0
      }</code>.
    </li>
    <li><code>end</code> is an object containing information about last filled cell: <code>{ row : 4, col : 1 }</code>.
    </li>
    <li><code>data</code> is an 2D array containing information about fill pattern: <code>[ ["1", "Ted"], ["1", "John"]
      ]</code>.
    </li>
  </ul>
</dd>

<dt>beforeChange (<code>changes: Array</code>, <code>source: String</code>)</dt>
<dd>Callback fired before one or more cells is changed. Its main purpose is to alter changes silently before input.
  Parameters:
  <ul>
    <li>
      <code>changes</code> is a 2D array containing information about each of the edited cells <code>[ [row, prop,
      oldVal, newVal], ... ]</code>.
      <ul>
        <li>To disregard a single change, set <code>changes[i]</code> to <code>null</code> or remove it from array using
          <code>changes.splice(i, 1)</code>.
        </li>
        <li>To alter a single change, overwrite the desired value to <code>changes[i][3]</code>.</li>
        <li>To cancel all edit, <code>return false</code> from the callback or set array length to 0 (<code>changes.length
          = 0</code>).
        </li>
      </ul>
    </li>
    <li>
      <code>source</code> is the name of a source of changes.
    </li>
  </ul>
</dd>

<dt>beforeChangeRender ()</dt>
<dd><br>
  <small>version added: 0.11</small>
</dd>

<dt>beforeColumnSort (<code>column: Number</code>, <code>order: Boolean</code>)</dt>
<dd>
  Callback fired before sorting the table. The <code>column</code> argument is a relative (displayed) index of a column
  that is about to be sorted. To get the absolute column index, just add the current column offset. You can get the
  offset by using <code>colOffset()</code> method.

</dd>

<!--<dt>beforeGet (<code>var: Object</code>)</dt>
<dd>Callback fired before getting single value from the data source array.</dd>-->

<dt>beforeGetCellMeta (<code>row: Number</code>, <code>col: Number</code>, <code>cellProperties: Object</code>)</dt>
<dd>Callback fired before getting cell settings.</dd>

<dt>beforeInit ()</dt>
<dd>Callback fired before Handsontable instance is initiated.<br>
  <b>Note:</b> this can be set only by global PluginHooks instance.
</dd>

<dt>beforeInitWalkontable()</dt>
<dd>Callback fired before Walkontable instance is initiated.<br>
  <br>
  <small>version added: 0.11</small>
</dd>

<dt>beforeKeyDown (<code>event: Object</code>)</dt>
<dd>Callback fired before keydown event is handled. It can be used to overwrite default key bindings. Caution - in your
  <code>beforeKeyDown</code> handler you need to call <code>event.stopImmediatePropagation()</code> to prevent default
  key behavior.
  <br>
  <small>version added: 0.9.0</small>
</dd>

<dt>beforeRemoveCol (<code>index: Number</code>, <code>amount: Number</code>)</dt>
<dd>Callback is fired when one or more columns are about to be removed. Parameters:
  <ul>
    <li><code>index</code> is an index of starter column.</li>
    <li><code>amount</code> is an anount of columns to be removed.</li>
  </ul>
</dd>

<dt>beforeRemoveRow (<code>index: Number</code>, <code>amount: Number</code>)</dt>
<dd>Callback is fired when one or more rows are about to be removed. Parameters:
  <ul>
    <li><code>index</code> is an index of starter row.</li>
    <li><code>amount</code> is an anount of rows to be removed.</li>
  </ul>
</dd>

<dt>beforeRender (<code>isForced: Boolean</code>)</dt>
<dd>Callback fired before Handsontable table is rendered. Parameters:
  <ul>
    <li><code>isForced</code> is <code>true</code> if rendering was triggered by a change of settings or data; or <code>false</code>
      if rendering was triggered by scrolling or moving selection.
    </li>
  </ul>
</dd>

<dt>beforeSet (<code>var: Object</code>)</dt>
<dd>Callback fired before setting single value from the data source array</dd>

<dt>beforeSetRangeEnd(<code>coords: Array</code>)</dt>
<dd>Callback fired before setting range is ended. Parameters:
  <ul>
    <li><code>coords</code> is WalkontableCellCoords array</li>
  </ul>
  <br>
  <small>version added: 0.11</small>
</dd>

<dt>beforeValidate (<code>value: Mixed</code>, <code>row: Number</code>, <code>prop: String</code>, <code>source:
  String</code>)
</dt>
<dd>A plugin hook executed before validator function, only if validator function is defined. This can be used to
  manipulate value of changed cell before it is applied to the validator function. <b>NOTICE:</b> this will not affect
  values of changes. This will change value ONLY for validation!
  <br>
  <small>version added: 0.9.5</small>
</dd>


<dt>modifyCol(<code>col: Number</code>)</dt>
<dd>
  Callback fired after column modify
  <br>
  <small>version added: 0.11</small>
</dd>

<dt>modifyColWidth (<code>width: Number</code>, <code>col: Number</code>)</dt>
<dd>
  Callback fired after modify column's width
  <br>
  <small>version added: 0.11</small>
</dd>


<dt>modifyRow( <code>row: Number</code>)</dt>
<dd>
  Callback fired after row modify
  <br>
  <small>version added: 0.11</small>
</dd>

<dt>modifyRowHeight (<code>height: Number</code>, <code>row: Number</code>)</dt>
<dd>
  Callback fired after modify hight of row
  <br>
  <small>version added: 0.11</small>
</dd>

</dl>

## Events available since 0.8
<dl>

  <dt>onBeforeChange (<code>changes: Array</code>, <code>source: String</code>)</dt>
  <dd><b>Deprecated!</b> Now event is called <code>beforeChange</code></dd>

  <dt>onChange (<code>changes: Array</code>, <code>source: String</code>)</dt>
  <dd><b>Deprecated!</b> Now event is called <code>afterChange</code>.</dd>

  <dt>onCopyLimit (<code>selectedRowsCount: Number</code>, <code>selectedColsCount: Number</code>, <code>copyRowsLimit:
    Number</code>, <code>copyColsLimit: Number</code>)
  </dt>
  <dd><b>Deprecated!</b> Now event is called <code>afterCopyLimit</code>.</dd>

  <dt>onSelection (<code>r: Number</code>, <code>p: Number</code>, <code>r2: Number</code>, <code>p2: Number</code>)
  </dt>
  <dd><b>Deprecated!</b> Now event is called <code>afterSelection</code></dd>

  <dt>onSelectionByProp (<code>r: Number</code>, <code>p: String</code>, <code>r2: Number</code>, <code>p2:
    String</code>)
  </dt>
  <dd><b>Deprecated!</b> Now event is called <code>afterSelectionByProp</code></dd>

  <dt>onSelectionEnd (<code>r: Number</code>, <code>c: Number</code>, <code>r2: Number</code>, <code>c2: Number</code>)
  </dt>
  <dd><b>Deprecated!</b> Now event is called <code>afterSelectionEnd</code></dd>

  <dt>onSelectionEndByProp (<code>r: Number</code>, <code>p: String</code>, <code>r2: Number</code>, <code>p2:
    String</code>)
  </dt>
  <dd><b>Deprecated!</b> Now event is called <code>afterSelectionEndByProp</code></dd>
</dl>