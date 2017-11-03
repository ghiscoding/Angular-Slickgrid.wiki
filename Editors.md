## Inline Editors
`Angular-Slickgrid` ships with a few default inline editors (checkbox, float, integer, text, longText). You can see the full list [here](https://github.com/ghiscoding/Angular-Slickgrid/tree/master/src/app/modules/angular-slickgrid/editors), however the `dateEditor` is causing some issues at library build and is not yet available for that reason. 

### How to use Inline Editors
Simply call the `editor` in your column definition with the `Editors` you want, as for example (`editor: Editors.text`). Here is an example with a full column definition: 
```javascript 
this.columnDefinitions = [      
      { id: 'title', name: 'Title', field: 'title', type: FieldType.string, editor: Editors.longText },
      { id: 'duration', name: 'Duration (days)', field: 'duration', type: FieldType.number, editor: Editors.text },
      { id: 'complete', name: '% Complete', field: 'percentComplete', type: FieldType.number, editor: Editors.integer },
      { id: 'effort-driven', name: 'Effort Driven', field: 'effortDriven', formatter: Formatters.checkmark, type: FieldType.number, editor: Editors.checkbox }
    ];
```

### Perform an action after edit (not yet in place)
To perform an action after the item changed, you can call the `onCellChange`

**Note:** 

This is not the recommended way since it would require to add a `onCellChange` to every every single column definition. What is ideal is to bind to a SlickGrid Event, for that you can take a look at this [Wiki - On Events](/ghiscoding/Angular-Slickgrid/wiki/Grid-&-DataView-Events)