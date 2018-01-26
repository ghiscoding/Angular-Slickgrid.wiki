OData Backend Service (for Pagination purposes) to get data from a backend server with the help of OData.

### Note
Use it when you need to support **Pagination** (that is when your dataset is rather large, more than 5k rows) with a OData endpoint. If your dataset is small (less than 5k rows), then go with a [regular grid](https://ghiscoding.github.io/Angular-Slickgrid/#/basic) with the "dataset.bind" property. SlickGrid can easily handle million of rows using a DataView object, but personally when the dataset is known to be large, I usually use a backend service (OData or GraphQL) and when it's small I go with a [regular grid](https://ghiscoding.github.io/Angular-Slickgrid/#/basic). 

## Implementation
To connect a backend service into `Angular-Slickgrid`, you simply need to modify your `gridOptions` and add a declaration of `backendServiceApi` and pass it the `service`. See below for the signature and an example further down below.

### Demo
[Demo Page](https://ghiscoding.github.io/Angular-Slickgrid/#/odata) / [Demo Component](https://github.com/ghiscoding/Angular-Slickgrid/blob/master/src/app/examples/grid-odata.component.ts)

### TypeScript Signature
```javascript
backendServiceApi: {
  // Backend Service instance (could be OData or GraphQL Service)
  service: BackendService;

  // add any options you might want to provide to the backend service
  options: {
      caseType: CaseType.pascalCase,
      top: 25
  },

  // On init (or on page load), what action to perform?
  onInit?: (query: string) => Promise<any> | Observable<any>;

  // Before executing the query, what action to perform? For example, start a spinner
  preProcess?: () => void;

  // On Processing, we get the query back from the service, and we need to provide a Promise/Observable. For example: this.http.get(myGraphqlUrl)
  process: (query: string) => Promise<any> | Observable<any>;

  // After executing the query, what action to perform? For example, stop the spinner
  postProcess: (response: any) => void;

  // Throttle the amount of requests sent to the backend. Default to 750ms
  filterTypingDebounce?: number;
}
```
As you can see, you mainly need to define which service to use (GridODataService or GraphQLService) and finally add the `process` and `postProcess` callback. 

#### App Module
Modify your `app.module.ts` to include the `GridOdataService`
```javascript
import { AngularSlickgridModule, GridOdataService } from 'angular-slickgrid';
// ...

@NgModule({
  declarations: [
    AppComponent,
    // ...
  ],
  imports: [
    AppRoutingRoutingModule,
    // ...
    AngularSlickgridModule
  ],
  providers: [GridOdataService],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

#### Grid Definition & call of `backendServiceApi`
##### Notes
- Pagination is optional and if not defined, it will use what is set in the  [Angular-Slickgrid - Global Options](https://github.com/ghiscoding/Angular-Slickgrid/blob/master/src/app/modules/angular-slickgrid/global-grid-options.ts)
- `onInit` is optional and is there to initialize the grid with data on first page load (typically the same call as `process`)
  - you could load the grid yourself outside of the `gridOptions` which is why it's optional
- `filterTypingDebounce` is a timer (in milliseconds) that waits for user input pause before querying the backend server
  - this is meant to throttle the amount of requests sent to the backend (we don't really want to query every keystroke)
  - 750ms is the default when not provided

##### Code
```javascript
import { Component, Injectable, OnInit } from '@angular/core';
import { GridOdataService } from 'angular-slickgrid';

@Injectable()

export class MyComponent implements OnInit {
  columnDefinitions: Column[];
  gridOptions: GridOption;
  dataset = [];

  constructor(private http: HttpClient, private odataService: GridOdataService) {}

  ngOnInit(): void {
    this.columnDefinitions = [
      // your column definitions
    ];

    this.gridOptions = {
      service: this.odataService,
      options: {
        caseType: CaseType.pascalCase,
        top: defaultPageSize
      }
      enableFiltering: true,
      enablePagination: true,
      pagination: {
        pageSizes: [10, 15, 20, 25, 30, 40, 50, 75, 100],
        pageSize: defaultPageSize,
        totalItems: 0
      },

      // define all the on Event callbacks
      preProcess: () => this.displaySpinner(true),
      process: (query) => this.getCustomerApiCall(query),
      postProcess: (response) => {
        this.displaySpinner(false);
        this.getCustomerCallback(response);
      },
      filterTypingDebounce: 700 // optional, DEFAULT to 750
    };
  }

  // Web API call
  getCustomerApiCall(odataQuery) {
    return this.http.get(`/api/getCustomers?${odataQuery}`).toPromise();
  }
```

### UI Sample of the OData demo

![Slickgrid Server Side](https://github.com/ghiscoding/Angular-Slickgrid/blob/master/screenshots/pagination.png)