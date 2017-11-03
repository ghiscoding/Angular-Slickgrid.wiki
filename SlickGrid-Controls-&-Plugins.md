### Column Picker
Enable by default and provides the list of field by doing a `right+click`, you can then hide/show the column you want. 

#### Grid Option
To enable/disable the Column Picker, simply call the `enableColumnPicker` flag in the Grid Options
```javascript
this.gridOptions = {
  enableColumnPicker: true
}
```

### Row Selection
Provide a way to do row selection and do actions with an Event callback function.

#### Grid Option
To enable/disable Row(s) Selection, you can call the `enableRowSelection` flag in the Grid Options. You could also choose to select the active row (`false` by default) by calling `rowSelection: { selectActiveRow: true; }`
```javascript
this.gridOptions = {
  enableRowSelection: true,
  rowSelection: {
    selectActiveRow: true;
  }
}
```

#### Event
You can `subscribe` to a SlickGrid Event (not an `Observable`) named `onSelectedRowsChanged` 