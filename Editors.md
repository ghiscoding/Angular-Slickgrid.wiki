##### updated doc to `1.x` version

### Index
- [Inline Editors](/ghiscoding/Angular-Slickgrid/wiki/Editors#inline-editors)
  - [Select (single/multi) Editors](/ghiscoding/Angular-Slickgrid/wiki/Editors#select-editors)
  - [Custom Editor](/ghiscoding/Angular-Slickgrid/wiki/Editors#custom-inline-editor)
- [onClick Editor (icon click)](/ghiscoding/Angular-Slickgrid/wiki/Editors#onclick-editor-icon-click)
- [Event through Slick Grid object](/ghiscoding/Angular-Slickgrid/wiki/Editors#event-through-slick-grid-object)
- [Select Editors](https://github.com/ghiscoding/Angular-Slickgrid/wiki/Editors#select-editors)
  - [Collection Label Prefix/Suffix](/ghiscoding/Angular-Slickgrid/wiki/Editors#collection-label-prefixsuffix)
  - [Collection Label Render HTML](/ghiscoding/Angular-Slickgrid/wiki/Editors#collection-label-render-html)
- [Custom Editors](/ghiscoding/Angular-Slickgrid/wiki/Editors#custom-inline-editor-1)

## Inline Editors
`Angular-Slickgrid` ships with a few default inline editors (checkbox, dateEditor, float, integer, text, longText, slider). You can see the full list [here](https://github.com/ghiscoding/Angular-Slickgrid/tree/master/src/app/modules/angular-slickgrid/editors). 

**Note:** For the Float Editor, you can provide decimal places with your column definition else it will be 0 decimal places by default (e.g. `editor: { params: { decimalPlaces: 2 }}`)

### Demo
[Demo Page](https://ghiscoding.github.io/Angular-Slickgrid/#/editor) / [Demo Component](https://github.com/ghiscoding/Angular-Slickgrid/blob/master/src/app/examples/grid-editor.component.ts)

### How to use Inline Editors
Simply call the `editor` in your column definition with the `Editors` you want, as for example (`editor: { model: Editors.text }`). Here is an example with a full column definition: 
```javascript 
this.columnDefinitions = [      
  { id: 'title', name: 'Title', field: 'title', type: FieldType.string, editor: { model: Editors.longText } },
  { id: 'duration', name: 'Duration (days)', field: 'duration', type: FieldType.number, editor: { model: Editors.text } },
  { id: 'complete', name: '% Complete', field: 'percentComplete', type: FieldType.number, editor: { model: Editors.integer } },
  { id: 'start', name: 'Start', field: 'start', type: FieldType.date, editor: { model: Editors.date } },
  { id: 'finish', name: 'Finish', field: 'finish', type: FieldType.date, editor: { model: Editors.date } },
  { id: 'effort-driven', name: 'Effort Driven', field: 'effortDriven', formatter: Formatters.checkmark, type: FieldType.number, editor: { model: Editors.checkbox } }
];
```

#### Editor Output Type
You could also define an `outputType` to an inline editor. The only built-in Editor with this functionality for now is the `dateEditor`. For example, on a date field, we can call this `outputType: fieldType.dateIso` (by default it uses `dateUtc` as the output):
```javascript
this.columnDefinitions = [  
 {  
    id: 'start', name: 'Start', field: 'start', 
    type: FieldType.date, 
    editor: { model: Editors.date }, 
    outputType: fieldType.dateIso 
  }
];
```

## Select Editors
The library ships with two select editors: [singleSelectEditor](/ghiscoding/Angular-Slickgrid/blob/master/src/app/modules/angular-slickgrid/editors/singleSelectEditor.ts) and the [multipleSelectEditor](/ghiscoding/Angular-Slickgrid/blob/master/src/app/modules/angular-slickgrid/editors/multipleSelectEditor.ts). Both support the [multiple-select](/ghiscoding/Angular-Slickgrid/tree/master/src/assets/lib/multiple-select) library, but fallback to the bootstrap form-control style if you decide to exclude this library from your build. These editors will work with a list of foreign key values (custom structure not supported) and can be displayed properly with the [collectionFormatter](/ghiscoding/Angular-Slickgrid/blob/master/src/app/modules/angular-slickgrid/formatters/collectionFormatter.ts). [example 3](https://ghiscoding.github.io/Angular-Slickgrid/#/editor) has all the details for you to get started with these editors.

Here's an example with a `collection`, `collectionFilterBy` and `collectionSortBy`

```javascript
this.columnDefinitions = [
  {
    id: 'prerequisites', name: 'Prerequisites', field: 'prerequisites',
    type: FieldType.string,
    editor: {
      model: Editors.multipleSelect,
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

### Collection Label Prefix/Suffix
You can use `labelPrefix` and/or `labelSuffix` which will concatenate the multiple properties together (`labelPrefix` + `label` + `labelSuffix`) which will used by each Select Filter option label.

For example
```javascript
// prepare a multiple-select array to filter with
// add a suffix to display "x days"
const multiSelectFilterArray = [];
for (let i = 0; i < NB_ITEMS; i++) {
  multiSelectFilterArray.push({ value: i, label: i, labelSuffix: ' days' });
}

this.columnDefinitions = [
    { 
      id: 'duration', name: 'Duration (days)', field: 'duration', 
      editor: {
        collection: multiSelectFilterArray,
        collectionSortBy: {
          property: 'value',
          sortDesc: true,
          fieldType: FieldType.number
        },
        model: Editors.multipleSelect,

        // we could add certain option(s) to the "multiple-select" plugin
        filterOptions: {
          maxHeight: 250,
          width: 175
        }
      }
    }
];
```

### Collection Label Render HTML
By default HTML is not rendered and the `label` will simply show HTML as text. But in some cases you might want to render it, you can do so by enabling the `enableRenderHtml` flag. 

**NOTE:** this is currently only used by the Editors that have a `collection` which are the `MultipleSelect` & `SingleSelect` Editors.

```javascript
this.columnDefinitions = [
  { 
    id: 'effort-driven', name: 'Effort Driven', field: 'effortDriven',
    formatter: Formatters.checkmark,
    type: FieldType.boolean,
    editor: {
      // display checkmark icon when True
      enableRenderHtml: true,
      collection: [{ value: '', label: '' }, { value: true, label: 'True', labelPrefix: `<i class="fa fa-check"></i> ` }, { value: false, label: 'False' }],
      model: Editors.singleSelect
    }
  }
];
```

#### Default Sanitize-Html Options
If you find that the HTML that you passed is being sanitized and you wish to change it, then you can change the default `sanitizeHtmlOptions` property defined in the Global Grid Options, for more info on how to change these global options, see the [Wiki - Global Grid Options](/ghiscoding/Angular-Slickgrid/wiki/Global-Options). The current defaults are:

```javascript
sanitizeHtmlOptions: {
    allowedTags: [ 'h3', 'h4', 'h5', 'h6', 'blockquote', 'p', 'a', 'ul', 'ol',
    'nl', 'li', 'b', 'i', 'strong', 'em', 'strike', 'code', 'hr', 'br', 'div',
    'table', 'thead', 'caption', 'tbody', 'tr', 'th', 'td', 'pre', 'iframe', 'span' ],
    allowedAttributes: { '*': ['*'] }
},
```

## Perform an action after inline edit
#### Recommended way
What is ideal is to bind to a SlickGrid Event, for that you can take a look at this [Wiki - On Events](/ghiscoding/Angular-Slickgrid/wiki/Grid-&-DataView-Events)

#### Not recommended
You could also, perform an action after the item changed event with `onCellChange`. However, this is not the recommended way, since it would require to add a `onCellChange` on every every single column definition (while you can do with 1 onEvent). 

### Custom Inline Editor
To create a Custom Editor, you need to create a `class` that will extend the [`Editors` interface](/ghiscoding/Angular-Slickgrid/blob/master/src/app/modules/angular-slickgrid/models/editor.interface.ts) and then use it in your grid with `editor: myCustomEditor` and that should be it. 

For Custom Editor class example, take a look at [custom-inputEditor.ts](/ghiscoding/Angular-Slickgrid/blob/master/src/app/examples/custom-inputEditor.ts)

```javascript
this.columnDefinitions = [
  {
    id: 'title2', name: 'Title, Custom Editor', field: 'title',
    type: FieldType.string,
    editor: {
      model: Editors.custom,        // use the "custom" type
      customEditor: CustomInputEditor // reference your custom editor class
    },
  }
];
```

### OnClick Editor (icon click)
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

### Event through Slick Grid object
You can also use the Slick Grid events as shown below

##### View
```html
<angular-slickgrid gridId="grid2"
     (onAngularGridCreated)="angularGridReady($event)"
     (sgOnCellChange)="onCellChanged($event.detail.eventData, $event.detail.args)"
     (sgOnClick)="onCellClicked($event.detail.eventData, $event.detail.args)"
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

## Custom Inline Editor
To create a Custom Editor, you need to create a `class` that will extend the [`Editors` interface](/ghiscoding/Angular-Slickgrid/blob/master/src/app/modules/angular-slickgrid/models/editor.interface.ts) and then use it in your grid with `editor: myCustomEditor` and that should be it. 

Once you are done with the class, just reference it's class name as the `editor`, for example:

##### Class implementing Editor
```javascript
export class IntegerEditor implements Editor {
  constructor(private args: any) {
    this.init();
  }

  init(): void {}
  destroy() {}
  focus() {}
  loadValue(item: any) {}
  serializeValue() {}
  applyValue(item: any, state: any) {}
  isValueChanged() {}
  validate() {}
}
```

##### Use it in your Column Definition
For Custom Editor class example, take a look at [custom-inputEditor.ts](/ghiscoding/Angular-Slickgrid/blob/master/src/app/examples/custom-inputEditor.ts)

```javascript
this.columnDefinitions = [
  {
    id: 'title2', name: 'Title, Custom Editor', field: 'title',
    type: FieldType.string,
    editor: {
      model: Editors.custom,        // use the "custom" type
      customEditor: CustomInputEditor // reference your custom editor class
    },
  }
];
```