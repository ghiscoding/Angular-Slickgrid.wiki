##### updated doc to `1.x` version

#### index
- CRUD Methods
  - [Add Item](/ghiscoding/Angular-Slickgrid/wiki/Add,-Update-or-Highlight-a-Datagrid-Item#add-an-item-row)
  - [Delete Item](/ghiscoding/Angular-Slickgrid/wiki/Add,-Update-or-Highlight-a-Datagrid-Item#delete-an-item-row)
  - [Update Item](/ghiscoding/Angular-Slickgrid/wiki/Add,-Update-or-Highlight-a-Datagrid-Item#update-an-item-row)
  - [Upsert Item](/ghiscoding/Angular-Slickgrid/wiki/Add,-Update-or-Highlight-a-Datagrid-Item#upsert-an-item-row)
  - [Default Option Flags](/ghiscoding/Angular-Slickgrid/wiki/Add,-Update-or-Highlight-a-Datagrid-Item#crud-default-option-flags)
- [Highlight a Row](/ghiscoding/Angular-Slickgrid/wiki/Add,-Update-or-Highlight-a-Datagrid-Item#highlight-a-row-item)

### Description
When working with the grid, you might want to Add / Update or Hightlight an item row from the Datagrid.

**Note:** This is strictly a client side event, you still have to implement any backend change yourself.

### Demo
[Demo Page](https://ghiscoding.github.io/Angular-Slickgrid/#/additem) / [Demo Component](/ghiscoding/Angular-Slickgrid/blob/master/src/app/examples/grid-additem.component.ts)

## CRUD Methods
### Add an Item (row)
Please note that you need to provide the `id` by yourself and remember that it has to be **unique**, else the `Slickgrid DataView` will throw you an error in the console.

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
import { Component, OnInit} from '@angular/core';
import { AngularGridInstance } from 'angular-slickgrid';

export class GridBasicComponent implements OnInit {
  columnDefinitions: Column[];
  gridOptions: GridOption;
  dataset: any[];

  ngOnInit(): void {
    this.columnDefinitions = [];
  }

  angularGridReady(angularGrid: AngularGridInstance) {
    this.angularGrid = angularGrid;
  }

  addNewItem() {
    const newItem = {
      id: this.dataset.length + 1, // it's up to you to decide on what the ID will be, as long as it's unique
      // ... your item properties
    };

    // add the item to the grid
    this.angularGrid.gridService.addItem(newItem);
  }
}
```

### Delete an Item (row)
To delete a row, you need to provide the object `id` to delete and the method will find it in the grid and remove it from the grid. Also please note that it's only deleting from the grid (by removing it from the DataView), it won't remove it from your database. 

##### View
```html
<angular-slickgrid gridId="grid2"
     (onAngularGridCreated)="angularGridReady($event)"
     (sgOnClick)="onCellClicked($event.detail.eventData, $event.detail.args)"
     [columnDefinitions]="columnDefinitions" 
     [gridOptions]="gridOptions" 
     [dataset]="dataset">
</angular-slickgrid>
```

##### Component
```javascript
import { Component, OnInit} from '@angular/core';
import { AngularGridInstance } from 'angular-slickgrid';

export class GridBasicComponent implements OnInit {
  columnDefinitions: Column[];
  gridOptions: GridOption;
  dataset: any[];

  ngOnInit(): void {
    this.columnDefinitions = [];
  }

  angularGridReady(angularGrid: AngularGridInstance) {
    this.angularGrid = angularGrid;
    this.gridObj = angularGrid.grid;
  }

  removeItem(itemId: number | string) {
    // remove the item from the grid
    this.angularGrid.gridService.deleteItemById(itemId);

    // or multiple Ids passed as an array (number or string)
    // this.angularGrid.gridService.deleteItemByIds([1, 2]); // e.g. remove user id 1 and 2
  }
}
```

### Update an Item (row)
Updating an item is very similar to adding an item. It does not require you to know the row number, it will try to find it by itself (it uses the "id" for that). 

##### Component
```javascript
import { Component, OnInit, Injectable } from '@angular/core';
import { AngularGridInstance } from 'angular-slickgrid';

@Injectable()
export class GridBasicComponent implements OnInit {
  columnDefinitions: Column[];
  gridOptions: GridOption;
  dataset: any[];

  angularGridReady(angularGrid: AngularGridInstance) {
    this.angularGrid = angularGrid;
  }

  ngOnInit(): void {
    this.columnDefinitions = [];
  }

  updateItem(upItem) {
    this.angularGrid.gridService.updateItem(upItem);
  }
}
```



### Upsert an Item (row)
Upsert will do an Insert when not found or update if it found the item already exist in the grid. 

##### Component
```javascript
import { Component, OnInit, Injectable } from '@angular/core';
import { AngularGridInstance } from 'angular-slickgrid';

@Injectable()
export class GridBasicComponent implements OnInit {
  columnDefinitions: Column[];
  gridOptions: GridOption;
  dataset: any[];

  angularGridReady(angularGrid: AngularGridInstance) {
    this.angularGrid = angularGrid;
  }

  ngOnInit(): void {
    this.columnDefinitions = [];
  }

  updateItem(upItem) {
    this.angularGrid.gridService.upsertItem(upItem);
  }
}
```

### CRUD Default Option Flags
All the CRUD methods have default option flags that can be changed which will do certain actions. The default option flags are the following for each of the CRUD method (upsert will use the flags of the insert or the update depending on which method it calls).
```ts
const GridServiceDeleteOptionDefaults: GridServiceDeleteOption = { triggerEvent: true };
const GridServiceInsertOptionDefaults: GridServiceInsertOption = { highlightRow: true, resortGrid: false, selectRow: false, triggerEvent: true };
const GridServiceUpdateOptionDefaults: GridServiceUpdateOption = { highlightRow: true, selectRow: false, triggerEvent: true };
```


## Highlight a row item
Highlighting a row is customizable with SASS, you can change the highlighted color and/or animation by changing the [SASS variables](https://github.com/ghiscoding/Angular-Slickgrid/blob/master/src/app/modules/angular-slickgrid/styles/_variables.scss) `$row-highlight-background-color` and/or `$row-highlight-fade-animation`
Take a look at all the available [SASS variables](https://github.com/ghiscoding/Angular-Slickgrid/blob/master/src/app/modules/angular-slickgrid/styles/_variables.scss).

##### Component
```javascript
import { Component, OnInit, Injectable } from '@angular/core';
import { AngularGridInstance } from 'angular-slickgrid';

@Injectable()
export class GridBasicComponent implements OnInit {
  columnDefinitions: Column[];
  gridOptions: GridOption;
  dataset: any[];

  angularGridReady(angularGrid: AngularGridInstance) {
    this.angularGrid = angularGrid;
  }

  ngOnInit(): void {
    this.columnDefinitions = [];
  }

  updateItem(rowNumber) {
    const fadingDelay = 2000; // in milliseconds

    // you can pass an optional fading delay (1500ms by default)
    this.angularGrid.gridService.highlightRow(rowNumber, fadingDelay);
  }
}
```