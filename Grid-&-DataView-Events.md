##### updated doc to `3.x` version

#### index
- [Example with Event Dispatch](/ghiscoding/Angular-Slickgrid/wiki/Grid-&-DataView-Events#example-with-event-dispatch-sg-on-x)
- [Example with Custom Event](/ghiscoding/Angular-Slickgrid/wiki/Grid-&-DataView-Events#example-with-custom-event)
- [Example with `(onAngularGridCreated)`](/ghiscoding/Angular-Slickgrid/wiki/Grid-&-DataView-Events#example-with-onangulargridcreated)
- [Error thrown in the IDE when using `strictTemplates`](/ghiscoding/Angular-Slickgrid/wiki/Grid-&-DataView-Events#error-thrown-in-the-ide-when-using-stricttemplates)

### Description
SlickGrid has a nice amount of [Grid Events](https://github.com/6pac/SlickGrid/wiki/Grid-Events) or [DataView Events](https://github.com/6pac/SlickGrid/wiki/Dataview-Events) which you can use by simply hooking a `subscribe` to them (please note, `subscribe` are custom `SlickGrid Event` and are **NOT** `RxJS Observables`, however they are very similar concept). To get access to all these events, you will have to bind to the `Grid` and the `DataView` objects which are exposed in `Angular-Slickgrid` with Custom Event (`Angular-Slickgrid` uses `emit` after the `Grid` and `DataView` becomes ready). Once these are called, it basically mean that the `Grid` and `DataView` are ready and we can `subscribe` to any of the [SlickGrid Events](https://github.com/6pac/SlickGrid/wiki/Grid-Events). There are 2 options to get access to all these events:

### Example with Event Dispatch `(onX)`
#### Event Dispatch is the preferred way to access any [Slick Grid](https://github.com/6pac/SlickGrid/wiki/Grid-Events) or [DataView Events](https://github.com/6pac/SlickGrid/wiki/Dataview-Events)
All the Slick Grid events (and DataView) are exposed through Event Dispatch and are available as `(onX)`and that's it, for example
##### View
```html
<angular-slickgrid 
     gridId="grid2"
     [columnDefinitions]="columnDefinitions" 
     [gridOptions]="gridOptions" 
     [dataset]="dataset"
     (onAngularGridCreated)="angularGridReady($event.detail)"
     (onCellChange)="onCellChanged($event.detail.eventData, $event.detail.args)"
     (onClick)="onCellClicked($event.detail.eventData, $event.detail.args)">
</angular-slickgrid>
```

##### Component
Hook yourself to the Changed event of the bindable grid object.

```javascript
export class GridEditorComponent {
  angularGridReady(angularGrid: AngularGridInstance) {
    this.angularGrid = angularGrid;

    // the Angular Grid Instance exposes both Slick Grid & DataView objects
    this.gridObj = angularGrid.slickGrid;
    this.dataViewObj = angularGrid.dataView;

    // it also exposes all the Services
    // this.angularGrid.resizerService.resizeGrid(10);
  }

  onCellChanged(e, args) {
    this.updatedObject = args.item;
    this.angularGrid.resizerService.resizeGrid(10);
  }

  onCellClicked(e, args) {
    // do something
  }
}
```

### Example with Custom Event
Angular-Slickgrid can trigger the following custom events that you can hook to. However please note that `onDataviewCreated`
and `onGridCreated` are a lot less used now since `onAngularGridCreated` now exposes both the Slick Grid & DataView objects.
- `onAngularGridCreated`
- `onDataviewCreated`
- `onGridCreated`
- `onBeforeGridCreate`
- `onBeforeGridDestroy`
- `onAfterGridDestroyed`


##### View
Bind `(onDataviewCreated)` and `(onGridCreated)` if you want to call any `SlickGrid` legacy functions.
```html
<angular-slickgrid 
  gridId="grid2" 
  (onDataviewCreated)="dataviewReady($event)" 
  (onGridCreated)="gridReady($event)"
  [columnDefinitions]="columnDefinitions" 
  [gridOptions]="gridOptions" 
  [dataset]="dataset">
</angular-slickgrid>
```

##### Component
Once the `Grid` and `DataView` are ready, you can subscribe to any [SlickGrid Events (click to see the full list)](https://github.com/6pac/SlickGrid/wiki/Grid-Events) and don't forget to **unsubscribe** to avoid unwanted behaviors and memory leak when your component is destroyed. See below for the `gridReady(grid)` and `dataviewReady(dataview)` functions. 
- The example shown below is subscribing to `onClick` and ask the user to confirm a delete, then will delete it from the `DataView`. 
- Technically, the `Grid` and `DataView` are created at the same time by `Angular-Slickgrid`, so it's ok to call the `dataViewObj` within some code of the `gridReady()` function since `DataView` object will already be available at that time.

```javascript
import { Component, Input, OnInit } from '@angular/core';
import { Editors, Formatters, GridExtraUtils } from 'angular-slickgrid';

@Component({
  templateUrl: './grid-editor.component.html'
})
export class GridEditorComponent implements OnInit {
  columnDefinitions: Column[];
  gridOptions: GridOption;
  dataset: any[];  
  dataviewObj: any;

  constructor() {}

  ngOnInit(): void {
    this.columnDefinitions = [
      { id: 'delete', field: 'id', formatter: Formatters.deleteIcon, maxWidth: 30 }
      // ...
    ];

    this.gridOptions = {
      editable: true,
      enableCellNavigation: true,
      autoEdit: true
    };
  }

  gridReady(grid) {
    grid.onCellChange.subscribe((e, args) => {
      console.log('onCellChange', args);
      // for example, CRUD with WebAPI calls
    });
    grid.onClick.subscribe((e, args) => {
      const column = GridExtraUtils.getColumnDefinitionAndData(args);

      if (column.columnDef.id === 'delete') {
        if (confirm('Are you sure?')) {
          this.dataviewObj.deleteItem(column.dataContext.id);
          this.dataviewObj.refresh();
        }
      }
    });

  }
  dataviewReady(dataview) {
    this.dataviewObj = dataview;
  }
}
```

### Example with `(onAngularGridCreated)`
Angular-Slickgrid now also expose the Slick Grid and DataView objects through the `(onAngularGridCreated)` event, for example:

##### View
```html
<span id="radioAutoEdit">
    <label class="radio-inline control-label" for="radioTrue">
        <input type="radio" name="inlineRadioOptions" id="radioTrue" checked [value]="isAutoEdit" (change)="setAutoEdit(true)"> ON (single-click)
    </label>
    <label class="radio-inline control-label" for="radioFalse">
        <input type="radio" name="inlineRadioOptions" id="radioFalse" [value]="isAutoEdit" (change)="setAutoEdit(false)"> OFF (double-click)
    </label>
</span>

<angular-slickgrid gridId="grid2"
          [columnDefinitions]="columnDefinitions"
          [gridOptions]="gridOptions"
          [dataset]="dataset"
          (onAngularGridCreated)="angularGridReady($event.detail)">
</angular-slickgrid>
```

##### Component
```javascript
import { AngularGridInstance, Column, GridOption } from 'angular-slickgrid';

export class MyApp {
  angularGrid: AngularGridInstance;
  columnDefinitions: Column[];
  gridOptions: GridOption;
  dataset: any[];
  isAutoEdit = true;
  gridObj: any;
  dataViewObj: any;


  angularGridReady(angularGrid: AngularGridInstance) {
    this.angularGrid = angularGrid;
    this.gridObj = angularGrid.slickGrid;
    this.dataViewObj = angularGrid.dataView;
  }

  /** Change dynamically `autoEdit` grid options */
  setAutoEdit(isAutoEdit) {
    this.isAutoEdit = isAutoEdit;
    this.gridObj.setOptions({ autoEdit: isAutoEdit }); // change the grid option dynamically
    return true;
  }

  collapseAllGroups() {
    this.dataviewObj.collapseAllGroups();
  }

  expandAllGroups() {
    this.dataviewObj.expandAllGroups();
  }
}
```

### Error thrown in the IDE when using `strictTemplates`
You might get some error thrown in your editor by the Angular-Language-Service, the error might 1 of these
```shell
Event onAngularGridCreated is not emitted by any applicable directives nor by angular-slickgrid element
```
or 
```shell
error TS2339: Property 'detail' does not exist on type 'Event'.
```
There are 3 possible solutions to fix this issue
1. disabled `strictTemplates`
2. define argument type as `Event` to avoid error then later cast it as a `CustomEvent`
```ts
angularGridReady(event: Event) {
    this.angularGrid = (event as CustomEvent).detail as AngularGridInstance;
}
```
3. use `$any()` in the View
```html
<angular-slickgrid gridId="grid1"
    [columnDefinitions]="columnDefinitions"
    [gridOptions]="gridOptions"
    [dataset]="dataset"                    
    (onAngularGridCreated)="angularGridReady($any($event).detail)">
</angular-slickgrid>
```
You can read more on the subject at:
- Stack Overflow question [Cannot use onAngularGridCreated emitter](https://stackoverflow.com/questions/71156193/cannot-use-onangulargridcreated-emitter/71245004#71245004)
- Discussion [#815](https://github.com/ghiscoding/Angular-Slickgrid/discussions/815)