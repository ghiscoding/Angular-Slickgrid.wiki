##### update doc to `1.x` version

### Index
- [Inline Editors](/ghiscoding/Angular-Slickgrid/wiki/Editors#inline-editors)
  - [Select (single/multi) Editors](/ghiscoding/Angular-Slickgrid/wiki/Editors#select-editors)
  - [Custom Editor](/ghiscoding/Angular-Slickgrid/wiki/Editors#custom-inline-editor)
- [onClick Editor (icon click)](/ghiscoding/Angular-Slickgrid/wiki/Editors#onclick-editor-icon-click)
- [Event through Slick Grid object](/ghiscoding/Angular-Slickgrid/wiki/Editors#event-through-slick-grid-object)

## Inline Editors
`Angular-Slickgrid` ships with a few default inline editors (checkbox, dateEditor, float, integer, text, longText). You can see the full list [here](https://github.com/ghiscoding/Angular-Slickgrid/tree/master/src/app/modules/angular-slickgrid/editors). 

**Note:** For the Float Editor, you can provide decimal places with `editor: { params: { decimalPlaces: 2 }}` to your column definition else it will be 0 decimal places by default.

### Demo
[Demo Page](https://ghiscoding.github.io/Angular-Slickgrid/#/editor) / [Demo Component](https://github.com/ghiscoding/Angular-Slickgrid/blob/master/src/app/examples/grid-editor.component.ts)

### How to use Inline Editors
Simply call the `editor` in your column definition with the `EditorType` you want, as for example (`editor: { type: EditorType.text }`). Here is an example with a full column definition: 
```javascript 
this.columnDefinitions = [      
      { id: 'title', name: 'Title', field: 'title', type: FieldType.string, editor: { type: EditorType.longText } },
      { id: 'duration', name: 'Duration (days)', field: 'duration', type: FieldType.number, editor: { type: EditorType.text } },
      { id: 'complete', name: '% Complete', field: 'percentComplete', type: FieldType.number, editor: { type: EditorType.integer } },
      { id: 'start', name: 'Start', field: 'start', type: FieldType.date, editor: { type: EditorType.date } },
      { id: 'finish', name: 'Finish', field: 'finish', type: FieldType.date, editor: { type: EditorType.date } },
      { id: 'effort-driven', name: 'Effort Driven', field: 'effortDriven', formatter: Formatters.checkmark, type: FieldType.number, editor: { type: EditorType.checkbox } }
    ];
```

#### Editor Output Type
You could also define an `outputType` to an inline editor. The only built-in Editor with this functionality for now is the `dateEditor`. For example, on a date field, we can call this `outputType: fieldType.dateIso` (by default it uses `dateUtc` as the output):
```javascript
this.columnDefinitions = [  
 { id: 'start', name: 'Start', field: 'start', type: FieldType.date, editor: { type: EditorType.date }, outputType: fieldType.dateIso }
];
```

### Select Editors
The library ships with two select editors: [singleSelectEditor](/ghiscoding/Angular-Slickgrid/blob/master/src/app/modules/angular-slickgrid/editors/singleSelectEditor.ts) and the [multipleSelectEditor](/ghiscoding/Angular-Slickgrid/blob/master/src/app/modules/angular-slickgrid/editors/multipleSelectEditor.ts). Both support the [multiple-select](/ghiscoding/Angular-Slickgrid/tree/master/src/assets/lib/multiple-select) library, but fallback to the bootstrap form-control style if you decide to exclude this library from your build. These editors will work with a list of foreign key values (custom structure not supported) and can be displayed properly with the [collectionFormatter](/ghiscoding/Angular-Slickgrid/blob/master/src/app/modules/angular-slickgrid/formatters/collectionFormatter.ts). [example 3](https://ghiscoding.github.io/Angular-Slickgrid/#/editor) has all the details for you to get started with these editors.

Here's an example with a `collection`, `collectionFilterBy` and `collectionSortBy`

```javascript
this.columnDefinitions = [
  {
    id: 'prerequisites', name: 'Prerequisites', field: 'prerequisites',
    type: FieldType.string,
    editor: {
      type: EditorType.multipleSelect,
      collection: Array.from(Array(12).keys()).map(k => ({ value: `Task ${k}`, label: `Task ${k}` })),
      collectionSortBy: {
        property: 'label',
        sortDesc: true
      },
      collectionFilterBy: {
        property: 'label',
        value: 'Task 2'
      }
    }
  }
];
```

### Perform an action after inline edit
#### Recommended way
What is ideal is to bind to a SlickGrid Event, for that you can take a look at this [Wiki - On Events](/ghiscoding/Angular-Slickgrid/wiki/Grid-&-DataView-Events)

#### Not recommended
You could also, perform an action after the item changed event with `onCellChange`. However, this is not the recommended way, since it would require to add a `onCellChange` on every every single column definition (while you can do with 1 onEvent). 

## Custom Inline Editor
To create a Custom Editor, you need to create a `class` that will extend the [`Editors` interface](https://github.com/ghiscoding/Angular-Slickgrid/blob/master/src/app/modules/angular-slickgrid/models/editor.interface.ts) and then use it in your grid with `editor: myCustomEditor` and that should be it. 

For Custom Editor class example, take a look at [custom-inputEditor.ts](/ghiscoding/Angular-Slickgrid/blob/master/src/app/examples/custom-inputEditor.ts)

```javascript
this.columnDefinitions = [
  {
    id: 'title2', name: 'Title, Custom Editor', field: 'title',
    type: FieldType.string,
    editor: {
      type: EditorType.custom,        // use the "custom" type
      customEditor: CustomInputEditor // reference your custom editor class
    },
  }
];
```

## OnClick Editor (icon click)
Instead of an inline editor, you might want to simply click on an edit icon that could call a modal window, or a redirect URL, or whatever you wish to do. For that you can use the inline `onCellClick` event and define a callback function for the action (you could also create your [Custom Formatter](https://github.com/ghiscoding/Angular-Slickgrid/wiki/Formatters)). 
- The `Formatters.editIcon` will give you a pen icon, while a `Formatters.deleteIcon` is an "x" icon
```javascript
this.columnDefinitions = [
   {
      id: 'edit', field: 'id',
      formatter: Formatters.editIcon,
      maxWidth: 30,
      onCellClick: (args: OnEventArgs) => {
        console.log(args);
      }
   },
   // ...
];
```
The `args` returned to the `onCellClick` callback is of type `OnEventArgs` which is the following:
```javascript
export interface OnEventArgs {
  row: number;
  cell: number;
  columnDef: Column;
  dataContext: any;
  dataView: any;
  grid: any;
  gridDefinition: GridOption;
}
```

## Event through Slick Grid object
You can also use the Slick Grid events as shown below

##### View
```html
<angular-slickgrid gridId="grid2"
            (onAngularGridCreated)="angularGridReady($event)"
            (onGridCreated)="gridReady($event)"
            (sg-on-cell-change)="onCellChanged($event.detail.eventData, $event.detail.args)"
            (sg-on-click)="onCellClicked($event.detail.eventData, $event.detail.args)"
            [columnDefinitions]="columnDefinitions" [gridOptions]="gridOptions" [dataset]="dataset">
        </angular-slickgrid>
```

##### Component
```javascript
  onCellChanged(e, args) {
    this.updatedObject = args.item;
    this.angularGrid.resizerService.resizeGrid(10);
  }

  onCellClicked(e, args) {
    const metadata = this.angularGrid.gridService.getColumnFromEventArguments(args);

    if (metadata.columnDef.id === 'edit') {
      this.alertWarning = `open a modal window to edit: ${metadata.dataContext.title}`;

      // highlight the row, to customize the color, you can change the SASS variable $row-highlight-background-color
      this.angularGrid.gridService.highlightRow(args.row, 1500);

      // you could also select the row, when using "enableCellNavigation: true", it automatically selects the row
      // this.angularGrid.gridService.setSelectedRow(args.row);
    } else if (metadata.columnDef.id === 'delete') {
      if (confirm('Are you sure?')) {
        this.angularGrid.gridService.deleteDataGridItemById(metadata.dataContext.id);
      }
    }
  }
```
