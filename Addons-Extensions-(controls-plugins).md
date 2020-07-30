### Description
SlickGrid, the core library, has multiple controls and plugins that can be added to SlickGrid to provide more capabilities. They are really addons that can be added and there are a few (Column Picker, Header Menu, Grid Menu, Draggable Grouping, Row Detail, ...). Within Angular-Slickgrid you can add them just be enabling certain flags (`enableColumnPicker`, `enableGridMenu`, ...). All of these SlickGrid controls/plugins have dedicated SlickGrid classes (e.g. `new Slick.Plugins.RowDetail()`) and so each addon is being instantiated, to get the instance reference then see below.


### How to get the Addon instance?
Sometime you maybe want to use some function of the addon, for example if we use the Row Detail in Angular-Slickgrid, we enable the flag `enableRowDetailView: true` (which internally will call `new Slick.Plugins.RowDetail()`) and we pass a few options through the `rowDetailView` grid options... but what if we want to collapse all the rows? Angular-Slickgrid doesn't expose that directly but what you can do is get the addon instance and call the `collapseAll()` from it. 

We can get the addon instance in 3 different ways, you choose whichever is easier for you (we'll demo with the Row Detail addon)

1. use `onExtensionRegistered` from the `rowDetailView` grid options
2. use the `(onAngularGridCreated)` and then use `getSlickgridAddonInstance()`
3. use the `(onAngularGridCreated)` and reference the addon instance via the `extensions.[addonName].instance`

#### Option 1. `onExtensionRegistered`
##### Component
```ts
export class MyComponent {
  rowDetailInstance: any;
  columnDefinitions: Column[];

  initGrid() {
    this.gridOptions = {
      enableRowDetailView: true,
      rowDetailView: {
        // ... other options
        onExtensionRegistered: (addon) => this.rowDetailInstance = addon,
      }
    };
  }

  closeAllRowDetail() {
    if (this.rowDetailInstance) {
      this.rowDetailInstance.collapseAll();
    }
  }
}
```

#### Option 2. `(onAngularGridCreated)` with `getSlickgridAddonInstance()`
##### View
```html
<angular-slickgrid gridId="grid2"
          [columnDefinitions]="columnDefinitions"
          [gridOptions]="gridOptions"
          [dataset]="dataset"
          (onAngularGridCreated)="angularGridReady($event)">
</angular-slickgrid>
```
##### Component
```ts
export class MyComponent {
  rowDetailInstance: any;
  angularGrid: AngularGridInstance;
  columnDefinitions: Column[];

  angularGridReady(angularGrid: AngularGridInstance) {
    this.angularGrid = angularGrid;
  }

  initGrid() {
    this.gridOptions = {
      enableRowDetailView: true,
      rowDetailView: {
        // ... other options
      }
    };
  }

  closeAllRowDetail() {
    if (this.rowDetailInstance) {
      this.rowDetailInstance.collapseAll();
    }
  }
}
```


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
          (onAngularGridCreated)="angularGridReady($event)">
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
