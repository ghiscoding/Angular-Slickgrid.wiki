##### updated doc to `1.x` version

#### index
- [Description](/ghiscoding/Angular-Slickgrid/wiki/Grid-State-&-Preset#descriptions)
- [Grid State](/ghiscoding/Angular-Slickgrid/wiki/Grid-State-&-Preset#grid-state-1)
- [Grid Presets](/ghiscoding/Angular-Slickgrid/wiki/Grid-State-&-Preset#grid-presets)
- [Grid State Event](/ghiscoding/Angular-Slickgrid/wiki/Grid-State-&-Preset#grid-state-event)

## Demo
Look at your developer console before leaving the page
#### Regular grid
[Demo Page](https://ghiscoding.github.io/Angular-Slickgrid/#/clientside) / [Demo Component](/ghiscoding/Angular-Slickgrid/blob/master/src/app/examples/grid-clientside.component.ts)

#### with Backend Service
[Demo Page](https://ghiscoding.github.io/Angular-Slickgrid/#/gridgraphql) / [Demo Component](/ghiscoding/Angular-Slickgrid/blob/master/src/app/examples/grid-graphql.component.ts)

## Descriptions
#### Grid State
The `Grid State` are what we defined as the currently used `Columns` / `Filters` / `Sorters` / `Pagination` of the actual grid (pagination is only returned when used with Backend Service API). The columns also include their (size, position order & visibility (show/hidden)).
#### Presets
Presets can be used to preset a grid with certain `Columns` / `Filters` / `Sorters` / `Pagination`. When we say `Columns`, we actually mean their size, order position and visibility (shown/hidden) in the grid.  
#### Combining the two together
So basically, the idea is to save the `Grid State` in Local Storage (or DB) before the grid gets destroyed and once we come back to that same page we can preset the grid with the exact same state as it was before leaving the page (just like if we were doing a forward/back button with browser history).

## Grid State
You can get the `Grid State` at any point in time. However if you wish to save the grid state before leaving the page and store that in Local Storage, then the best way is to use the `onBeforeGridDestroy` Event Emitter.

##### View
```html
<angular-slickgrid 
     gridId="grid2"
     [columnDefinitions]="columnDefinitions" 
     [gridOptions]="gridOptions" 
     [dataset]="dataset"
     (onAngularGridCreated)="angularGridReady($event)"
     (onBeforeGridDestroy)="saveCurrentGridState($event)">
</angular-slickgrid>
```

##### Component
```javascript
import { GridState } from 'angular-slickgrid';

@Component({
  templateUrl: './grid-demo.component.html'
})
export class GridDemoComponent {
  angularGrid: AureliaGridInstance;

  angularGridReady(angularGrid: any) {
    this.angularGrid = angularGrid;
  }

  // you can save it to Local Storage of DB in this call
  saveCurrentGridState(grid) {
    const gridState: GridState = this.angularGrid.gridStateService.getCurrentGridState();
    console.log('Leaving page with current grid state', gridState);
  }
}
```

### Using Grid Presets & Filter SearchTerm(s)
What happens when we use the grid `presets` and a [Filter Default SearchTerms](/ghiscoding/Angular-Slickgrid/wiki/Select-Filter#default-search-terms)? In this case, the `presets` will win over filter `searchTerms`. The cascading order of priorities is the following
1. Do we have any `presets`? Yes use them, else go to step 2
2. Do we have any Filter `searchTerms`? Yes use them, else go to step 3
3. No `presets` and no `searchTerms`, load grid with default grid & column definitions

## Grid Presets
### Structure
The current structure of a Grid Presets is the following
```javascript
export interface CurrentColumn {
  columnId: string;
  cssClass?: string;
  headerCssClass?: string;
  width?: number;
}
export interface CurrentFilter {
  columnId: string;
  operator?: OperatorType | OperatorString;
  searchTerms?: SearchTerm[];
}
export interface CurrentSorter {
  columnId: string;
  direction: SortDirection | SortDirectionString;
}
export interface GridState {
  columns?: CurrentColumn[] | null;
  filters?: CurrentFilter[] | null;
  sorters?: CurrentSorter[] | null;
  pagination?: {
    pageNumber: number;
    pageSize: number;
  };
}
```

#### Example
For example, we can set `presets` on a grid like so:
**Component**
```javascript
import { GridState } from 'angular-slickgrid';

@Component({
  templateUrl: './grid-demo.component.html'
})
export class GridDemoComponent {
  angularGrid: AureliaGridInstance;

  ngOnInit(): void {
    this.columnDefinitions = [
      { id: 'name', name: 'Name', field: 'name', filterable: true, sortable: true, sortable: true },
      { id: 'duration', name: 'Duration', field: 'duration', filterable: true, sortable: true },
      { id: 'complete', name: '% Complete', field: 'percentComplete', filterable: true, sortable: true },
    ];

    this.gridOptions = {
      enableFiltering: true,

      // use columnDef searchTerms OR use presets as shown below
      presets: {
        // the column position in the array is very important and represent
        // the position that will show in the grid
        columns: [
          { columnId: 'duration', width: 88, headerCssClass: 'customHeaderClass' },
          { columnId: 'complete', width: 57 }
        ],
        filters: [
          { columnId: 'duration', searchTerms: [2, 22, 44] },
          { columnId: 'complete', searchTerms: ['>5'] }
        ],
        sorters: [
          { columnId: 'duration', direction: 'DESC' },
          { columnId: 'complete', direction: 'ASC' }
        ],

        // with Backend Service ONLY, you can also add Pagination info
        pagination: { pageNumber: 2, pageSize: 20 }
      }
    };
}
```

### Grid State Event
There are 2 ways of subscribing to GridState Service event changed.
1. Through `(onGridStateServiceChanged)` Event Emitter (recommended)
2. Through `onGridStateChanged` Observable on the GridState Service.

Examples
#### 1. `(onGridStateServiceChanged)` Event Emitter (recommended)
##### View
```html
<angular-slickgrid gridId="grid1"
         [columnDefinitions]="columnDefinitions"
         [gridOptions]="gridOptions"
         [dataset]="dataset"
         (onGridStateServiceChanged)="gridStateChanged($event)">
</angular-slickgrid>
```
##### Component
```javascript
import { GridStateChange } from 'angular-slickgrid';

export class ExampleComponent implements OnInit {
  gridStateChanged(gridState: GridStateChange) {
    console.log('Grid State changed:: ', gridState);
  }
}
```

#### 2. Through `onGridStateChanged` Observable on the GridState Service 
##### View
```html
<angular-slickgrid 
     gridId="grid2"
     [columnDefinitions]="columnDefinitions" 
     [gridOptions]="gridOptions" 
     [dataset]="dataset"
     (onAngularGridCreated)="angularGridReady($event)"
     (onBeforeGridDestroy)="saveCurrentGridState($event)">
</angular-slickgrid>
```
##### Component
```javascript
import { AureliaGridInstance, GridStateChange } from 'angular-slickgrid';

export class ExampleComponent implements OnInit, OnDestroy {
  angularGrid: AureliaGridInstance;
  gridStateSub: Subscription;

  angularGridReady(angularGrid: AureliaGridInstance) {
    this.angularGrid = angularGrid;
    this.gridStateSub = this.angularGrid.gridStateService.onGridStateChanged.subscribe((data: GridStateChange) => console.log(data));
  }

  ngOnDestroy() {
    this.gridStateSub.unsubscribe();
  }
}
```