### **NOTICE: This document can be out of date. Since Handsontable 0.15.0 documentation was moved  to [docs.handsontable.com](http://docs.handsontable.com).**

After Handsontable is constructed, you can modify the grid behavior using the available public methods.

## How to call methods

These are 2 equal ways to call a Handsontable method:

```javascript
//all following examples assume that you constructed Handsontable like this
var exampleContainer1 = document.getElementById('example1');
var ht = new Handsontable(exampleContainer1, options);

//now, to use setDataAtCell method, you can call method on the instance returned by the constructor (RECOMMENDED)
ht.setDataAtCell(0, 0, 'new value');
```
Alternatively, you can call the method using jQuery wrapper (**obsolete**, requires initialization using [our jQuery guide](http://handsontable.com/demo/jquery.html)
```javascript
$('#example1').handsontable('setDataAtCell', 0, 0, 'new value');
```

## Methods

This is the list of available public methods, grouped by their functionality:

### General methods

<dl>
  <dt>updateSettings (<code>options: Object</code>)</dt>
    <dd>Use it if you need to change configuration after initialization</dd>

  <dt>getSettings ()</dt>
    <dd>Returns an object containing the current grid settings</dd>

  <dt>loadData (<code>data: Array</code>)</dt>
    <dd>Reset all cells in the grid to contain data from the <code>data</code> array</dd>

<dt>listen ()</dt>
	<dd>Listen to keyboard input on document body
<br><small>version added: 0.11</small>
	</dd>

<dt>getCellRenderer (<code>row: Number</code>, <code>col: Number</code>)</dt>
    <dd>Returns renderer type
    <br><small>version added: 0.11</small>
    </dd>
  
<dt>unlisten ()</dt>
  <dd>Stop listening to keyboard input on document body
<br><small>version added: 0.11</small>
</dd> 
  
<dt>isListening ()</dt>
  <dd>Returns <code>true</code> if current Handsontable instance is listening to keyboard input on document body
<br><small>version added: 0.11</small>
 </dd>
  
  <dt>render ()</dt>
    <dd>Rerender the table</dd>

  <dt>destroy ()</dt>
    <dd>Remove grid from DOM</dd>
    


  <dt>validateCells (<code>callback: Function</code>)</dt>
    <dd>Validates all cells using their validator functions and calls callback when finished. Does not render the view.</dd>  
</dl>

### Get data methods

<dl>
  <dt>getData ()
      <br>getData (<code>row: Number</code>, <code>col: Number</code>, <code>row2: Number</code>, <code>col2: Number</code>)</dt>
    <dd>Return the current data object (the same that was passed by <code>data</code> configuration option or <code>loadData</code> method). Optionally you can provide cell range <code>row</code>, <code>col</code>, <code>row2</code>, <code>col2</code> to get only a fragment of grid data</dd>

  <dt>getDataAtCell (<code>row: Number</code>, <code>col: Number</code>)</dt>
    <dd>Return cell value at <code>row</code>, <code>col</code>. <code>row</code> and <code>col</code> are the  <strong>visible</strong> indexes (note that if columns were reordered or sorted, the current order will be used)</dd>

  <dt>getDataAtRowProp (<code>row: Number</code>, <code>prop: String</code>)</dt>
    <dd>Same as above, except instead of <code>col</code>, you provide name of the object property (e.g. <code>'first.name'</code>)</dd>

  <dt>getDataAtRow (<code>row: Number</code>)</dt>
    <dd>Returns a single row of the data (array or object, depending on what you have). <code>row</code> is the <strong>visible</strong> index of the row 
	<br><small>version added: 0.9-beta2</small>
	</dd>

<dt>getSourceDataAtRow (<code>row: Number</code>)</dt>
    <dd>Returns a single row of the data (array or object, depending on what you have). <code>row</code> is the index of the row in the data source
	<br><small>version added: 0.11.0-beta3</small>
	</dd>

  <dt>getDataAtCol (<code>col: Number</code>)</dt>
    <dd>Returns array of column values from the data source. <code>col</code> is the <strong>visible</strong> index of the column 
	<br><small>version added: 0.9-beta2</small>
	</dd>

<dt>getSourceDataAtCol (<code>col: Number</code>)</dt>
    <dd>Returns array of column values from the data source. <code>col</code> is the index of the row in the data source
	<br><small>version added: 0.11.0-beta3</small>
	</dd>

  <dt>getDataAtProp (<code>prop: String</code>)</dt>
    <dd>Given the object property name (e.g. <code>'first.name'</code>), returns array of column values from the data source.
	<br><small>version added: 0.9-beta2</small>
	</dd>

  <dt>getCopyableData (<code>startRow: Number</code>, <code>startCol: Number</code>, <code>endRow: Number</code>, <code>endCol: Number</code>)</dt>
    <dd>Get value of selected range. Each column is separated by tab, each row is separated by new line character
	<br><small>version added: 0.11</small>
	</dd>
  
  	<dt>getValue ()</dt>
    <dd>Returns value of selected cell
	<br><small>version added: 0.11</small>
	</dd>
</dl>

### Set data methods

<dl>
  <dt>setDataAtCell (<code>row: Number</code>, <code>col: Number</code>, <code>value: Mixed</code>, <code>source: String (Optional)</code>)
      <br>setDataAtCell (<code>changes: Array</code>, <code>source: String (Optional)</code>)</dt>
    <dd>Set new value to a cell. To change many cells at once, pass an array of <code>changes</code> in format <code>[ [row, col, value], ... ]</code> as the only parameter. <code>col</code> is the index of <strong>visible</strong> column (note that if columns were reordered, the current order will be used). <code>source</code> is a flag for before/afterChange events. If you pass only array of changes then <code>source</code> could be set as second parameter.</dd>

  <dt>setDataAtRowProp (<code>row: Number</code>, <code>prop: String</code>, <code>value: Mixed</code>, <code>source: String (Optional)</code>)
      <br>setDataAtRowProp (<code>changes: Array</code>, <code>source: String (Optional)</code>)</dt>
    <dd>Same as above, except instead of <code>col</code>, you provide name of the object property (e.g. <code>[0, 'first.name', 'Jennifer']</code>).</dd>

  <dt>populateFromArray (<code>row: Number</code>, <code>col: Number</code>, <code>input: Array</code>, <code>endRow: Number</code>, <code>endCol: Number</code>, <code>source: String (Optional)</code>, <code>populateMethod: String (Optional)</code>)</dt>
    <dd>Populate cells at position with 2D <code>input</code> array (e.g. <code>[ [1, 2], [3, 4] ]</code>). 
	<br>Use <code>endRow</code>, <code>endCol</code> when you want to cut input when certain row is reached. 
	<br>Optional <code>source</code> parameter (default value "populateFromArray") is used to identify this call in the resulting events (beforeChange, afterChange).
	<br>Optional <code>populateMethod</code> parameter (default value "overwrite", possible values "shift_down" and "shift_right") has the same effect as pasteMethod option (see <a href="https://github.com/warpech/jquery-handsontable/wiki/Options">Options</a> page)
	<br><small>version added: 0.9.0</small>
	</dd>

  <dt>spliceCol (<code>col: Number</code>, <code>index: Number</code>, <code>amount: Number</code>, <code>element1: Mixed</code>, ..., <code>elementN: Mixed</code>)</dt>
    <dd>Adds/removes data from the column. This function works is modelled after <a href="https://developer.mozilla.org/en-US/docs/JavaScript/Reference/Global_Objects/Array/splice">Array.splice</a>. Parameter <code>col</code> is the index of column in which do you want to do splice. Parameter <code>index</code> is the row index at which to start changing the array. If negative, will begin that many elements from the end. Parameter <code>amount</code>, is the number of old array elements to remove. If the amount is 0, no elements are removed. Fourth and further parameters are the <code>elements</code> to add to the array. If you don't specify any elements, spliceCol simply removes elements from the array.
	<br><small>version added: 0.9-beta2</small></dd>

<dt>spliceRow (<code>row: Number</code>, <code>index: Number</code>, <code>amount: Number</code>, <code>element1: Mixed</code>, ..., <code>elementN: Mixed</code>)</dt>
    <dd>Adds/removes data from the row. This function works is modelled after <a href="https://developer.mozilla.org/en-US/docs/JavaScript/Reference/Global_Objects/Array/splice">Array.splice</a>. Parameter <code>row</code> is the index of row in which do you want to do splice. Parameter <code>index</code> is the column index at which to start changing the array. If negative, will begin that many elements from the end. Parameter <code>amount</code>, is the number of old array elements to remove. If the amount is 0, no elements are removed. Fourth and further parameters are the <code>elements</code> to add to the array. If you don't specify any elements, spliceCol simply removes elements from the array.
	<br><small>version added: 0.11</small></dd>

</dl>

### Alter grid (create, remove rows and columns)

<dl>
  <dt>alter (<code>'insert_row'</code>, <code>index: Number</code>, <code>amount: Number (Optional)</code>, <code>source: String (Optional)</code>)</dt>
    <dd>Insert new row(s) above the row at given <code>index</code>. If index is <code>null</code> or <code>undefined</code>, the new row will be added after the current last row. Default <code>amount</code> equals 1</dd>

  <dt>alter (<code>'insert_col'</code>, <code>index: Number</code>, <code>amount: Number (Optional)</code>, <code>source: String (Optional)</code>)</dt>
    <dd>Insert new column(s) before the column at given <code>index</code>. If index is <code>null</code> or <code>undefined</code>, the new column will be added after the current last column. Default <code>amount</code> equals 1</dd>

  <dt>alter (<code>'remove_row'</code>, <code>index: Number</code>, <code>amount: Number (Optional)</code>, <code>source: String (Optional)</code>)</dt>
    <dd>Remove the row(s) at given <code>index</code>. Default <code>amount</code> equals 1</dd>

  <dt>alter (<code>'remove_col'</code>, <code>index: Number</code>, <code>amount: Number (Optional)</code>, <code>source: String (Optional)</code>)</dt>
    <dd>Remove the column(s) at given <code>index</code>. Default <code>amount</code> equals 1</dd>
</dl>

### Cell methods

<dl>
  <dt>getCell (<code>row: Number</code>, <code>col: Number</code>, <code>topmost: Boolean</code>)</dt>
    <dd>
	  Returns TD element for given <code>row</code>, <code>col</code> if it is rendered on screen.
	  <br>Returns <code>null</code> if the TD is not rendered on screen (probably because that part of table is not visible).
<br>If the <code>topmost</code> parameter is <code>true</code>, returns the topmost cell from all overlays (such as fixed rows/columns).
	</dd>

  <dt>getCellMeta (<code>row: Number</code>, <code>col: Number</code>)</dt>
    <dd>Return cell properties for given <code>row</code>, <code>col</code> coordinates</dd>

<dt>setCellMeta (<code>row: Number</code>, <code>col: Number</code>, <code>key: String</code>, <code>val: String</code>)</dt>
    <dd>Sets cell meta data object <code>key</code> corresponding to params <code>row</code>, <code>col</code> 
<br><small>version added: 0.11</small></dd>

  <dt>destroyEditor (<code>revertOriginal: Boolean (Optional)</code>)</dt>
    <dd>Destroys current editor, renders and selects current cell. If revertOriginal == false, edited data is saved. Otherwise previous value is restored</dd>
</dl>

### Selection methods

<dl>
  <dt>selectCell (<code>row: Number</code>, <code>col: Number</code>, <code>row2: Number</code>, <code>col2: Number</code>, <code>scrollToSelection: Boolean (Optional)</code>)</dt>
    <dd>Select cell <code>row</code>, <code>col</code> or range finishing at <code>row2</code>, <code>col2</code>. By default, viewport will be scrolled to selection</dd>

  <dt>deselectCell ()</dt>
    <dd>Deselect current selection</dd>

  <dt>getSelected ()</dt>
    <dd>Return index of the currently selected cells as an array <code>[startRow, startCol, endRow, endCol]</code>. Start row and start col are the coordinates of the active cell (where the selection was started).</dd>

<dt>getSelectedRange ()</dt>
    <dd>Returns current selection as a WalkontableCellRange object. Returns undefined if there is no selection.
    <br><small>version added: 0.11</small></dd>
  
<dt>clear ()</dt>
    <dd>Clears grid
    <br><small>version added: 0.11</small></dd>

</dl>

### Grid information methods

<dl>
  <dt>countRows ()</dt>
    <dd>Returns total number of rows in the grid</dd>

  <dt>countCols ()</dt>
    <dd>Returns total number of columns in the grid</dd>
  
  <dt>colToProp (<code>column: Number</code>)</dt>
    <dd>Returns property name that corresponds with the given column index</dd>

  <dt>rowOffset ()</dt>
    <dd>Returns index of first visible row</dd>

  <dt>colOffset ()</dt>
    <dd>Returns index of first visible column</dd>

  <dt>countVisibleRows ()</dt>
    <dd>Returns number of visible rows</dd>

  <dt>countVisibleCols ()</dt>
    <dd>Returns number of visible columns</dd>

  <dt>countEmptyRows (<code>ending: Boolean (Optional)</code>)</dt>
    <dd>Returns number of empty rows. If the optional <code>ending</code> parameter is true, returns number of empty rows at the bottom of the table</dd>

  <dt>countEmptyCols (<code>ending: Boolean (Optional)</code>)</dt>
    <dd>Returns number of empty columns. If the optional <code>ending</code> parameter is true, returns number of empty columns at right hand edge of the table</dd>

  <dt>isEmptyRow (<code>row: Number</code>)</dt>
    <dd>Returns true if the row at the given index is empty, false otherwise</dd>

  <dt>isEmptyCol (<code>col: Number</code>)</dt>
    <dd>Returns true if the column at the given index is empty, false otherwise</dd>

  <dt>getRowHeader (<code>row: Number</code>)</dt>
    <dd>Returns array of row headers (if they are enabled). If param <code>row</code> given, return header at given row as string</dd>

  <dt>getColHeader (<code>col: Number</code>)</dt>
    <dd>Returns array of col headers (if they are enabled). If param <code>col</code> given, return header at given col as string</dd>

<dt>hasRowHeaders ()</dt>
    <dd>Returns information of this table is configured to display row headers
    <br><small>version added: 0.11</small>
</dd>

<dt>hasColHeaders ()</dt>
    <dd>Returns information of this table is configured to display column headers
    <br><small>version added: 0.11</small>
</dd>

<dt>getColWidth (<code>col: Number</code>)</dt>
    <dd>Return column width
    <br><small>version added: 0.11</small>
</dd>
  
  <dt>getRowHeight (<code>row: Number</code>)</dt>
    <dd>Return row height
    <br><small>version added: 0.11</small>
</dd>

  <dt>propToCol (<code>property: String</code>)</dt>
    <dd>Returns column index that corresponds with the given property</dd>

</dl>


### Undo/redo methods

<dl>
  <dt>clearUndo ()</dt>
    <dd>Clear undo history</dd>

  <dt>isUndoAvailable ()</dt>
    <dd>Return true if undo can be performed, false otherwise</dd>

  <dt>isRedoAvailable ()</dt>
    <dd>Return true if redo can be performed, false otherwise</dd>

  <dt>undo ()</dt>
    <dd>Undo last edit</dd>

  <dt>redo ()</dt>
    <dd>Redo edit (used to reverse an undo)</dd>
</dl>

### Plugin specific methods

<dl>
  <dt>sort (<code>column: Number</code>, <code>order: Boolean</code>)</dt>
    <dd>Sorts table content by cell values in given <code>column</code>, using <code>order</code>. <code>column</code> is a zero-based column index. Order of sorting can be either ascending (<code>order</code> = <code>true</code>) or descending (<code>order</code> = <code>false</code>).

<p>
<strong>Note I</strong>: This method is only available when <code>columnSorting</code> plugin is enabled. See <a href="http://handsontable.com/demo/sorting.html">column sorting demo</a> for details. 
</p>

<p>
<strong>Note II</strong>: Running this method will not alter the table data. Sorting takes place only in view layer. 
</p>

</dd>

</dl>