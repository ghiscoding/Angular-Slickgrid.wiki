You might find yourself re-using the same configurations over and over, in that case we got you covered. You can change any of the global options directly in your App Module through `forRoot` which accept an optional object of Grid Options.

```javascript
import { AngularSlickgridModule } from 'angular-slickgrid';

@NgModule({
  declarations: [ ... ],
  imports: [
    AngularSlickgridModule.forRoot({
      enableAutoResize: true,
      autoResize: {
        containerId: 'grid-container',
        sidePadding: 15
      },
      enableFiltering: true,
      enableCellNavigation: true,
      enablePagination: true,
      enableRowSelection: true,
      enableTranslate: true,
      ...
    }),
    ...
  ],
  providers: [ ... ]
});

export class AppModule { }
```
