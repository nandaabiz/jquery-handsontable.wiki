### **NOTICE: This document can be out of date. Since Handsontable 0.15.0 documentation was moved  to [docs.handsontable.com](http://docs.handsontable.com).**

## Table of contents

On this page:
- [Constructor options](Options#constructor-options)
- [Column options](Options#column-options)
- [Cell options](Options#cell-options)
- [How does cascading configuration work](Options#how-does-cascading-configuration-work)
- [How to save data locally](Options#how-to-save-data-locally)

## Constructor options

Constructor options are applied using an object literal passed as a first argument to the Handsontable constructor. Example:

```javascript
var exampleContainer = document.getElementById('example1');
var hot = new Handsontable(exampleContainer, {
 data: myArray,
 width: 400,
 height: 300
})
```

List of options that are interpreted by `Handsontable()` constructor:

<dl>

<dt>autoColumnSize : Boolean (default <code>false</code> if colWidths is set, <code>true</code> otherwise)</dt>
<dd>Setting to true enables the autoColumnSize plugin, which makes sure each
  column gets enough space to show its content.
</dd>

<dt>
  autoComplete : Array (default <code>undefined</code>)
</dt>
<dd>
  Autocomplete definitions.
  <br>See <a href="http://handsontable.com/demo/autocomplete.html">demo/autocomplete.html</a> for examples and
  definitions.
</dd>

<dt>
  autoWrapCol : Boolean (default <code>false</code>)
</dt>
<dd>
  If true, pressing ENTER or down arrow in the last row will move to first row in next column
</dd>

<dt>
  autoWrapRow : Boolean (default <code>false</code>)
</dt>
<dd>
  If true, pressing TAB or right arrow in the last column will move to first column in next row
</dd>

<dt>
  cells : Function(row, col, prop) (default <code>undefined</code>)
</dt>
<dd>
  Defines the cell properties for given <code>row</code>, <code>col</code>, <code>prop</code> coordinates
  <br>See <strong>Cells</strong> section below for more detailed explanation
</dd>

<dt>
  className : String
</dt>
<dd>
  Defines the CSS class name that will be applied to cells or a single cell (if used inside <code>cells</code> or <code>cell</code> configuration option). Predefined class names: <code>htLeft</code>, <code>htCenter</code>, <code>htRight</code>, <code>htJustify</code>, <code>htTop</code>, <code>htMiddle</code>, <code>htBottom</code>. Class names can be mixed, separated by space. 
  <br>Alignment changes can be tracked using <code>afterSetCellMeta</code> hook callback.
  <br><small>Version added: 0.11.0</small>
</dd>

<dt>
  colHeaders : Boolean (default <code>false</code>)
  <br>colHeaders : Array <code>[A, B, C, ...]</code>
  <br>colHeaders : Function <code>function(index) { return ... }</code>
</dt>
<dd>
  Setting <code>true</code> or <code>false</code> will enable or disable the default column headers (A, B, C). You can
  also define an array <code>['One', 'Two', 'Three', ...]</code> or a function to define the headers. If a function is
  set the index of the column is passed as a parameter.
</dd>

<dt>
  colWidths : Array (default <code>[50, ..]</code>)
  <br>colWidths : Function (index)
  <br>colWidths : Number
  <br>colWidths : String
</dt>
<dd>
  Defines column widths in pixels. Accepts number, string (that will be converted to number), array of numbers (if you
  want to define column width separately for each column) or a function (if you want to set column width dynamically on
  each render)
</dd>

<dt>
  columnSorting : Boolean (default <code>false</code>)
</dt>
<dd>
  Turn on <a href="http://handsontable.com/demo/sorting.html">Column sorting</a>
</dd>

<dt>
  columns : Array (default <code>undefined</code>)
</dt>
<dd>
  Defines the cell properties and data binding for certain columns. <strong>Notice:</strong> Using this option sets a
  fixed number of columns (options <code>startCols</code>, <code>minCols</code>, <code>maxCols</code> will be ignored).
  <br>See <strong>Options</strong> section below for more detailed explanation
  <br>See <a href="http://handsontable.com/demo/datasources.html">demo/datasources.html</a> for examples
</dd>

<dt>
  comments : Boolean (default <code>false</code>)
  <br>comments : Array <code>[ {row: 1, col: 1, comment: "Test comment"} ]</code>
</dt>
<dd>
  If true, enables Comments plugin, which enables applying cell comments through the context menu (configurable with context menu keys <code>commentsAddEdit</code>, <code>commentsRemove</code>).
  <br>To initialize Handsontable with predefined comments, provide cell coordinates and comment texts in form of an array.
  <br>See <a href="http://handsontable.com/demo/comments.html">Comments</a> demo for examples.
  <br><small>Version added: 0.11.0</small>
</dd>

<dt>
  contextMenu : Boolean (default <code>false</code>)
  <br>contextMenu : Array
</dt>
<dd>
  Defines if the right-click context menu should be enabled. Context menu allows to create new row or column at any
  place in the grid. Possible values: <code>true</code> (to enable basic options), <code>false</code> (to disable
  completely) or array of any available strings: <code>["row_above", "row_below", "col_left", "col_right", "remove_row",
  "remove_col", "undo", "redo", "sep1", "sep2", "sep3"]</code>.
  <br>See <a href="http://handsontable.com/demo/contextmenu.html">demo/contextmenu.html</a> for examples
</dd>

<dt>
  copyColsLimit : Number (default <code>1000</code>)
</dt>
<dd>
  Maximum number of columns than can be copied to clipboard using CTRL+C
</dd>

<dt>copyPaste : Boolean (default <code>true</code>)</dt>
<dd>Setting to true enables the copyPaste plugin, which enables the copying and pasting to the clipboard.</dd>

<dt>
  copyRowsLimit : Number (default <code>1000</code>)
</dt>
<dd>
  Maximum number of rows than can be copied to clipboard using CTRL+C
</dd>

<dt>
  currentColClassName : String (default <code>undefined</code>)
</dt>
<dd>
  Class name for all visible columns in current selection
</dd>

<dt>
  currentRowClassName : String (default <code>undefined</code>)
</dt>
<dd>
  Class name for all visible rows in current selection
</dd>

<dt>
  customBorders : Boolean (default <code>false</code>)
  <br>customBorders : Array <code>[{ row: 2, col: 2, left: {width:2, color: 'red'}, right: {width:1, color: 'green'}, top: /*...*/, bottom: /*...*/ }]</code>
  <br>customBorders : Array <code>[{ range:{ from:{ row: 1, col: 1 }, to:{ row: 3, col: 4 } }, left: { /*...*/ }, right: { /*...*/ }, top: { /*...*/ }, bottom: { /*...*/ } }]</code>
</dt>
<dd>
  If true, enables Custom Borders plugin, which enables applying custom borders through the context menu (configurable with context menu key <code>borders</code>).
  <br>To initialize Handsontable with predefined custom borders, provide cell coordinates and border styles in form of an array.
  <br>See <a href="http://handsontable.com/demo/custom_borders.html">Custom Borders</a> demo for examples.
  <br><small>Version added: 0.11.0</small>
</dd>

<dt>
  data : Array of Arrays (default <code>[ [] ]</code>)
  <br>data : Array of Objects
  <br>data : Function
</dt>
<dd>
  Initial data source that will be bound to the data grid <strong>by reference</strong> (editing data grid alters the
  data source.
  See <a href="http://handsontable.com/demo/understanding_reference.html">Understanding binding as reference</a>
</dd>

<dt>
  dataSchema : Object (default like the first data row - Array or Object)
</dt>
<dd>
  Defines the structure of a new row when data source is an object. See <a
  href="http://handsontable.com/demo/datasources.html">demo/datasources.html</a> for examples
</dd>

<dt>debug: Boolean : Boolean (default <code>false</code>)</dt>
<dd>Setting to true enables the debug mode, currently used to test the correctness of the row and column header fixed
  positioning on a layer above the master table.
</dd>

<dt>
  enterBeginsEditing : Boolean (default <code>true</code>)
</dt>
<dd>
  If true, ENTER begins editing mode (like Google Docs). If false, ENTER moves to next row (like Excel) and adds new row
  if necessary. TAB adds new column if necessary.
</dd>

<dt>
  enterMoves : Object (default <code>{row: 1, col: 0}</code>)
  <br>enterMoves : Function(event)
</dt>
<dd>
  Defines cursor move after <kbd>ENTER</kbd> is pressed (<kbd>SHIFT</kbd>+<kbd>ENTER</kbd> uses negative vector). Can be
  an object or a function that returns an object. The <code>event</code> argument passed to the function is a <code>DOM Event</code>
  object received after a <kbd>ENTER</kbd> key has been pressed. This <code>event</code> object can be used to check
  whether user pressed <kbd>ENTER</kbd> or <kbd>SHIFT</kbd> + <kbd>ENTER</kbd>.
</dd>

<dt>
  fillHandle : Boolean (default <code>true</code>)
  <br>fillHandle : String
</dt>
<dd>
  Enables the fill handle (drag-down and copy-down) functionality, which shows the small rectangle in bottom right
  corner of the selected area, that let's you expand values to the adjacent cells.
  <br>Possible values: <code>true</code> (to enable in all directions), <code>"vertical"</code> or
  <code>"horizontal"</code> (to enable in one direction), <code>false</code> (to disable completely).

  Setting to true enables the fillHandle plugin, which
</dd>

<dt>fixedColumnsLeft : Number (default <code>0</code>)</dt>
<dd>Allows to specify the number of columns fixed (aka freezed) on the left side of the table</dd>

<dt>fixedRowsTop : Number (default <code>0</code>)</dt>
<dd>Allows to specify the number of rows fixed (aka freezed) on the top of the table</dd>

<dt>fragmentSelection : Boolean (default <code>false</code>)</dt>
<dd>Setting to true enables selecting just a fragment of the text within a single cell or between adjacent cells.</dd>

<dt>
  groups : Boolean (default <code>false</code>)
  <br>groups : Array <code>[{ cols: [0, 2] }, { cols: [5, 15], rows: [0, 5] }]</code>
</dt>
<dd>
  If true, enables Grouping plugin, which enables applying expandable row and column groups.
  <br>To initialize Handsontable with predefined groups, provide row or column group start and end coordinates in form of an array.
  <br>See <a href="http://handsontable.com/demo/grouping.html">Grouping</a> demo for examples.
  <br><small>Version added: 0.11.4</small>
</dd>

<dt>
  height : Number (default <code>undefined</code>)
  <br>height : Function
</dt>
<dd>
  Height of the grid. Can be a number or a function that returns a number
</dd>

<dt>invalidCellClassName : String (default <code>htInvalid</code>)</dt>
<dd>CSS class name for cells that did not pass validation.</dd>

<dt>
  isEmptyCol : Function(col) (default <code>undefined</code>)
</dt>
<dd>
  Lets you overwrite the default <code>isEmptyCol</code> method
</dd>

<dt>
  isEmptyRow : Function(row) (default <code>undefined</code>)
</dt>
<dd>
  Lets you overwrite the default <code>isEmptyRow</code> method
</dd>

<dt>
  manualColumnMove : Boolean (default <code>false</code>)<br>
  manualColumnMove : Array
</dt>
<dd>
  Turn on <a href="http://handsontable.com/demo/column_move.html">Manual column move</a>, if set to a boolean or
  define initial column order, if set to an array of column indexes.
</dd>

<dt>
  manualColumnResize : Boolean (default <code>false</code>)<br>
  manualColumnResize : Array
</dt>
<dd>
  Turn on <a href="http://handsontable.com/demo/column_resize.html">Manual column resize</a>, if set to a boolean
  or define initial column resized widths, if set to an array of numbers.
</dd>

<dt>
  manualRowMove : Boolean (default <code>false</code>)<br>
  manualRowMove : Array
</dt>
<dd>
  Turn on <a href="http://handsontable.com/demo/column_move.html">Manual row move</a>, if set to a boolean or
  define initial row order, if set to an array of row indexes.

    <br>
    <small>version added: 0.11.0</small>
</dd>

<dt>manualRowResize : Boolean (default <code>false</code>)</dt>
<dd>
  Turn on <a href="http://handsontable.com/demo/column_resize.html">Manual row resize</a>, if set to a boolean
  or define initial row resized heights, if set to an array of numbers.

    <br>
    <small>version added: 0.11.0</small>
</dd>

<dt>
  maxCols : Number (default <code>Infinity</code>)
</dt>
<dd>
  Maximum number of columns
</dd>

<dt>
  maxRows : Number (default <code>Infinity</code>)
</dt>
<dd>
  Maximum number of rows
</dd>

<dt>mergeCells : Boolean (default <code>false</code>)
  <br>mergeCells : Array
</dt>
<dd>Setting to true or array enables the mergeCells plugin, which enables the merging of the cells. (see <a
  href="http://handsontable.com/demo/merge_cells.html">demo</a>). You can provide the merged cells on the pageload if
  you feed the mergeCells option with an array.
</dd>

<dt>
  minCols : Number (default <code>0</code>)
</dt>
<dd>
  Minimum number of columns. At least that many of columns will be created during initialization
</dd>

<dt>
  minRows : Number (default <code>0</code>)
</dt>
<dd>
  Minimum number of rows. At least that many of rows will be created during initialization
</dd>

<dt>
  minSpareCols : Number (default <code>0</code>)
</dt>
<dd>
  When set to 1 (or more), Handsontable will add a new column at the end of grid if there are no more empty columns
</dd>

<dt>
  minSpareRows : Number (default <code>0</code>)
</dt>
<dd>
  When set to 1 (or more), Handsontable will add a new row at the end of grid if there are no more empty rows
</dd>

<dt>
  multiSelect : Boolean (default <code>true</code>)
</dt>
<dd>
  If true, selection of multiple cells using keyboard or mouse is allowed
</dd>

<dt>noWordWrapClassName : String (default <code>htNoWrap</code>)</dt>
<dd>CSS class name added to cells with cell meta <code>wordWrap: false</code>.
    <br>
    <small>version added: 0.11.0</small></dd>

<dt>observeChanges : Boolean (default <code>false</code>)</dt>
<dd>Setting to true enables the observeChanges plugin, which automatically renders
  the table when a change in the data source is observed.
</dd>

<dt>observeDOMVisibility : Boolean (default <code>true</code>)</dt>
<dd>When set to true, the table is rerendered when it is detected that it was made visible in DOM.</dd>

<dt>
  outsideClickDeselects : Boolean (default <code>true</code>)
</dt>
<dd>
  If true, mouse click outside the grid will deselect the current selection
</dd>

<dt>
  pasteMode : String (default <code>"overwrite"</code>)
</dt>
<dd>
  Defines paste (CTRL+V) behavior. Default value <code>"overwrite"</code> will paste clipboard value over current
  selection.
  <br>When set to <code>"shift_down"</code>, clipboard data will be pasted in place of current selection, while all
  selected cells are moved down.
  <br>When set to <code>"shift_right"</code>, clipboard data will be pasted in place of current selection, while all
  selected cells are moved right.
</dd>

<dt>
  persistentState : Boolean (default <code>false</code>)
</dt>
<dd>
  Turn on saving the state of column sorting, columns positions and columns sizes in local storage. For more information
  see <a href="https://github.com/handsontable/handsontable/wiki/Options#how-to-save-data-locally">How to save data
  locally</a>.
</dd>

<dt>placeholder : Boolean (default <code>false</code>)
  <br>placeholder : String
</dt>
<dd>When set to an non-empty string, displayed as the cell content for empty cells.</dd>

<dt>placeholderCellClassName : String (default <code>htPlaceholder</code>)</dt>
<dd>CSS class name for cells that have a placeholder in use.</dd>

<dt>readOnlyCellClassName : String (default <code>htDimmed</code>)</dt>
<dd>CSS class name for read-only cells.</dd>

<dt>
  rowHeaders : Boolean (default <code>false</code>)
  <br>rowHeaders : Array <code>[1, 2, 3, ...]</code>
  <br>rowHeaders : Function <code>function(index) { return ... }</code>
</dt>
<dd>
  Setting <code>true</code> or <code>false</code> will enable or disable the default row headers (1, 2, 3). You can also
  define an array <code>['One', 'Two', 'Three', ...]</code> or a function to define the headers. If a function is set
  the index of the rowis passed as a parameter.
</dd>

<dt>search : Boolean (default <code>false</code>)</dt>
<dd>Setting to true enables the search plugin (see <a href="http://handsontable.com/demo/search.html">demo</a>)</dd>

<dt>
  startCols : Number (default <code>5</code>)
</dt>
<dd>
  Initial number of columns. <strong>Notice:</strong> This option only has effect in Handsontable constructor and only if
  <code>data</code> option is not provided
</dd>

<dt>
  startRows : Number (default <code>5</code>)
</dt>
<dd>
  Initial number of rows. <strong>Notice:</strong> This option only has effect in Handsontable constructor and only if
  <code>data</code> option is not provided
</dd>

<dt>
  stretchH : String (default <code>"none"</code>)
</dt>
<dd>
  <a href="http://handsontable.com/demo/scroll.html">Column stretching</a> mode. Possible values: <code>"none"</code>,
  <code>"last"</code>, <code>"all"</code>.
</dd>

<dt>
  tabMoves : Object (default <code>{row: 0, col: 1}</code>)
  <br>tabMoves : Function
</dt>
<dd>
  Defines cursor move after <kbd>TAB</kbd> is pressed (<kbd>SHIFT</kbd>+<kbd>TAB</kbd> uses negative vector). Can be an
  object or a function that returns an object. The <code>event</code> argument passed to the function is a <code>DOM Event</code>
  object received after a <kbd>TAB</kbd> key has been pressed. This <code>event</code> object can be used to check
  whether user pressed <kbd>TAB</kbd> or <kbd>SHIFT</kbd> + <kbd>TAB</kbd>.
</dd>

<dt>
  undo : Boolean (default <code>true</code>)
</dt>
<dd>
  If true, undo/redo functionality is enabled
</dd>

<dt>
  width : Number (default <code>undefined</code>)
  <br>width : Function
</dt>
<dd>
  Width of the grid. Can be a number or a function that returns a number
</dd>

<dt>wordWrap : Boolean (default <code>true</code>)</dt>
<dd>When set to true, the text of the cell content is wrapped if it does not fit in
  the fixed column width.
    <br>
    <small>version added: 0.11.0</small>
</dd>

</dl>

## Column options

Column options are applied as `columns` property passed to the Handsontable constructor. Example:

```javascript
var exampleContainer = document.getElementById('example');
var hot = new Handsontable(exampleContainer, {
  columns: [
    {
     //column options for the first column
     type: 'numeric',
     format: '0,0.00 $'
    },
    {
     //column options for the second column
     type: 'text',
     readOnly: true
    }
  ]
})
```

The list below presents some, but not all column options. Additional options may exist, depending on the cell renderer/editor:

<dl>
  <dt>allowInvalid : Boolean (default <code>true</code>)</dt>
  <dd>If set to true, cells will accept value that is marked as invalid by cell <code>validator</code>, with a
    background color automatically applied using CSS class <code>htInvalid</code>.
    <br>If set to false, cells will not accept invalid value.
    <br>
    <small>version added: 0.9.5</small>
  </dd>

  <dt>copyable : Boolean (default <code>true</code>)</dt>
  <dd>Make cell copyable (pressing CTRL+C on your keyboard moves its value to system clipboard).
    <br>Note: this setting is <code>false</code> by default for cells with type <code>password</code>.
    <br>
    <small>version added: 0.10.2</small>
  </dd>

  <dt>editor : String|Function (default <code>"text"</code>)</dt>
  <dd>String or rendering function.
    <br>String may be one of the following predefined values: autocomplete, checkbox, text, date, handsontable.
    <br>Function will receive the following arguments: <code>function(instance, td, row, col, prop, value,
      cellProperties) {}</code>
    <br>You can map your own function to a string like this: <code>Handsontable.cellLookup.renderer.myEditor =
      myEditor</code>
  </dd>

  <dt>type : String (default <code>"text"</code>)</dt>
  <dd>Shortcut to define combination of cell renderer and editor for the column. Possible values: text, <a
    href="http://handsontable.com/demo/numeric.html">numeric</a>, <a
    href="http://handsontable.com/demo/date.html">date</a>, <a href="http://handsontable.com/demo/checkbox.html">checkbox</a>,
    <a href="http://handsontable.com/demo/autocomplete.html">autocomplete</a>, <a
      href="http://handsontable.com/demo/handsontable.html">handsontable</a>.
  </dd>

  <dt>readOnly : Boolean (default <code>false</code>)</dt>
  <dd>Make cell <a href="http://handsontable.com/demo/readonly.html">read only</a>.</dd>

  <dt>renderer : String|Function (default <code>"text"</code>)</dt>
  <dd>String or rendering function.
    <br>String may be one of the following predefined values: autocomplete, checkbox, text, numeric.
    <br>Function will receive the following arguments: <code>function(instance, TD, row, col, prop, value,
      cellProperties) {}</code>
    <br>You can map your own function to a string like this: <code>Handsontable.cellLookup.renderer.myRenderer =
      myRenderer</code>
  </dd>

  <dt>trimWhitespace : Boolean (default <code>"true"</code>)</dt>
  <dd>Make Handsontable trim the whitespace from entered content.</dd>

  <dt>validator (<code>value: Mixed</code>, <code>callback: Function</code>)
    <br>validator : RegExp Object
  </dt>
  <dd>A usually small function or regular expression that validates the input. After you determine if the
    input is valid, execute <code>callback(true)</code> or <code>callback(false)</code> to proceed with the
    execution.
    <br>In function, <code>this</code> binds to cellProperties.
    <br>
    <small>version added: 0.9.5</small>
  </dd>
</dl>
 
## Cell options

Any constructor or column option may be overwritten for a particular cell (row/column combination), using `cell` array passed to the Handsontable constructor. Example:

```javascript
var exampleContainer = document.getElementById('example');
var hot = new Handsontable(exampleContainer, {
 cell: [
  {row: 0, col: 0, readOnly: true}
 ]
});
```

Or using `cells` function property to the Handsontable constructor. Example:

```javascript
var exampleContainer = document.getElementById('example');
var hot = new Handsontable(exampleContainer, {
  cells: function (row, col, prop) {
    var cellProperties = {}
    if(row === 0 && col === 0) {
      cellProperties.readOnly = true;
    }
    return cellProperties;
  }
})
```

## How does cascading configuration work

Handsontable 0.9 and newer is using *Cascading Configuration*, which is fast way to provide configuration options for whole table, its columns and particular cells.

Consider the following example:

```js
var exampleContainer = document.getElementById('example');
var hot = new Handsontable(exampleContainer, {
  readOnly: true,
  columns: [
    {readOnly: false},
    {},
    {}
  ],
  cells: function (row, col, prop) {
    var cellProperties = {}
    if(row === 0 && col === 0) {
      cellProperties.readOnly = true;
    }
    return cellProperties;
  }
});
```

The above notation will result in all TDs being *read only*, except for first column TDs which will be *editable*, except for the TD in top left corner which will still be *read only*.

### The Cascading Configuration model

##### 1. Constructor

Configuration options that are provided using first-level `Handsontable(container, {option: "value"})` and `updateSettings` method.

##### 2. Columns

Configuration options that are provided using second-level object `Handsontable(container, {columns: {option: "value"}]})`

##### 3. Cells

Configuration options that are provided using second-level function `Handsontable(container, {cells: function: (row, col, prop){ /* ... */}})`

### Architecture performance

The Cascading Configuration model is based on prototypal inheritance. It is much faster and memory efficient compared to the previous model that used jQuery extend. See: http://jsperf.com/extending-settings

## How to save data locally.

You can save any sort of data in local storage in to preserve table state between page reloads. In order to enable data storage mechanism, `persistantState` option must be set to `true` (you can set it either during Handsontable initialization or using the `updateSettings` method). When `persistentState` is enabled it exposes 3 hooks:
<dl>
  <dt>persistentStateSave (<code>key: String</code>, <code>value: Mixed</code>)</dt>
  <dd>Saves <code>value</code> under given <code>key</code> in browser local storage.</dd>

  <dt>persistentStateLoad (<code>key: String</code>, <code>valuePlaceholder: Object</code>)</dt>
  <dd>Loads <code>value</code>, saved under given <code>key</code>, form browser local storage. The loaded <code>value</code> will be saved in <code>valuePlaceholder.value</code> (this is due to specific behaviour of <code>PluginHooks.execute()</code> method). If no value have been saved under <code>key</code> <code>valuePlaceholder.value</code> will be <code>undefined</code>.</dd>

  <dt>persistentStateReset (<code>key: String</code>)</dt>
  <dd>Clears the value saved under <code>key</code>. If no <code>key</code> is given, all values associated with table will be cleared.</dd>
</dl>

### Why should I use `persistentState` rather than regular LocalStorage API?
The main reason behind using `persistentState` hooks rather than regular LocalStorage API is that it ensures separation of data stored by multiple Handsontable instances. In other words, if you have two (or more) instances of Handsontable on one page, data saved by one instance won't be accessible by the second instance. Those two instances can store data under the same key and no data would be overwritten.

**Important notice**: In order for the data separation to work properly, make sure that each instance of Handsontable has a unique `id`.