OData Backend Service to get data from a backend server with the help of OData.

## Implementation
To connect a backend service into `Angular-Slickgrid`, you simply need to modify your `gridOptions` and add a declaration of `onBackendEventApi` and pass it the `service`. See below for the signature and an example further down below.

### TypeScript Signature
```javascript
onBackendEventApi: {
  onInit?: (query: string) => Promise<any> | Observable<any>;
  preProcess?: () => void;
  process: (query: string) => Promise<any> | Observable<any>;
  postProcess: (response: any) => void;
  service: BackendService;
  filterTypingDebounce?: number;
}
```
As you can see, you mainly need to define which service to use (GridODataService or GraphQLService) and finally add the `process` and `postProcess` callback. 

#### App Module
Modify your `app.module.ts` to include the `GridOdataService`
```javascript
import { AdminUserComponent } from './admin/users/admin-user.component';
import { GridOdataService, GraphqlService } from 'angular-slickgrid';
import { HttpModule } from '@angular/http';
import { HttpClientModule } from '@angular/common/http';
import { GridBasicComponent } from './examples/grid-basic.component';
import { GridFormatterComponent } from './examples/grid-formatter.component';
import { GridClientSideComponent } from './examples/grid-clientside.component';
import { GridGraphqlComponent } from './examples/grid-graphql.component';
import { GridOdataComponent } from './examples/grid-odata.component';
import { AppRoutingRoutingModule } from './app-routing.module';
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';

import { AppComponent } from './app.component';
import { AngularSlickgridModule } from 'angular-slickgrid';

@NgModule({
  declarations: [
    AppComponent,
    AdminUserComponent,
    GridBasicComponent,
    GridClientSideComponent,
    GridFormatterComponent,
    GridGraphqlComponent,
    GridOdataComponent
  ],
  imports: [
    AppRoutingRoutingModule,
    BrowserModule,
    HttpClientModule,
    HttpModule,
    AngularSlickgridModule
  ],
  providers: [GraphqlService, GridOdataService],
  bootstrap: [AppComponent]
})
export class AppModule { }
```
#### Grid Definition & call of `onBackendEventApi`
**Note:** 
- Pagination is optional and if not defined, it will use what is set in the  [Angular-Slickgrid - Global Options](https://github.com/ghiscoding/Angular-Slickgrid/blob/master/src/app/modules/angular-slickgrid/global-grid-options.ts)
- `onInit` is optional and is there to initialize the grid with data on first page load (typically the same call as `process`)
  - you could load the grid yourself outside of the `gridOptions` which is why it's optional
```javascript
import { Component, Injectable, OnInit } from '@angular/core';
import { GridOdataService } from 'angular-slickgrid';

@Injectable()

export class MyComponent implements OnInit {
  columnDefinitions: Column[];
  gridOptions: GridOption;
  dataset = [];

  constructor(private http: HttpClient, private odataService: GridOdataService) {
    this.odataService.initOptions({
      caseType: CaseType.pascalCase,
      top: defaultPageSize
    });
  }
  ngOnInit(): void {
    this.columnDefinitions = [
      // your column definitions
    ];

    this.gridOptions = {
      enableFiltering: true,
      enablePagination: true,
      pagination: {
        pageSizes: [10, 15, 20, 25, 30, 40, 50, 75, 100],
        pageSize: defaultPageSize,
        totalItems: 0
      },
      onBackendEventApi: {
        preProcess: () => this.displaySpinner(true),
        process: (query) => this.getCustomerApiCall(query),
        postProcess: (response) => {
          this.displaySpinner(false);
          this.getCustomerCallback(response);
        },
        filterTypingDebounce: 700,
        service: this.odataService
      }
    };
  }

  // Web API call
  getCustomerApiCall(odataQuery) {
    return this.http.get(`/api/getCustomers?${odataQuery}`).toPromise();
  }
```

### UI Sample of the OData demo

![Slickgrid Server Side](https://github.com/ghiscoding/Angular-Slickgrid/blob/master/screenshots/pagination.png)