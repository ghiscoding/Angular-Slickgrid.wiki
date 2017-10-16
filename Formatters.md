### Formatters
#### Definition
`Formatters` are functions use to change and format the displayed data in the grid. Please note that they are not affecting the input data, only the displayed data in the grid changes (what shows up in the grid). 

A good example of a `Formatter` could be a column name `isActive` which is a `boolean` field with input data of as `True` or `False`. User would prefer to simply see a checkbox as a visual indication representing the `True` flag, for this behavior you can use `Formatters.checkmark` which will use `Font-Awesome` icon of `fa-check` when `True` or an empty string when `False`.

#### Provided Formatters
`Angular-Slickgrid` ships with a few `Formatters` by default which helps with common fields. To use any of them, you need to import `Formatters` and in the `columnDefinitions`, you then add a `formatter: Formatters.checkmark` (replace `checkmark` by the formatter you want to call) to the column you want to use formatter (as shown below).
```javascript
import { Formatters } from 'angular-slickgrid/angular-slickgrid';

export class GridBasicComponent implements OnInit {
  columnDefinitions: Column[];
  gridOptions: GridOption;
  dataset: any[];

  ngOnInit(): void {
    this.columnDefinitions = [
      { id: 'title', name: 'Title', field: 'title' },
      { id: 'duration', name: 'Duration (days)', field: 'duration' },
      { id: '%', name: '% Complete', field: 'percentComplete', formatter: Formatters.percentComplete },
      { id: 'start', name: 'Start', field: 'start', formatter: Formatters.dateIso },
      { id: 'finish', name: 'Finish', field: 'finish', formatter: Formatters.dateIso },
      { id: 'effort-driven', name: 'Effort Driven', field: 'effortDriven', formatter: Formatters.checkmark }
    ];
  }
}
```

#### List of provided `Formatters`
- `checkbox` : a simple HTML checkbox (it's preferable to use `checkmark` for a better UI)
- `checkmark` : uses Font-Awesome (fa-check) 
- `dateIso` : represents a Date in ISO format (YYYY-MM-DD)
- `dateTimeIso` : represents a Date in ISO format and time in 24 hours format (YYYY-MM-DD h:mm:ss) 
- `dateTimeIsoAmPm` : represents a Date in ISO format and time in AM/PM format (YYYY-MM-DD h:mm:ss a) 
- `dateUs` : represents a Date in US format (MM/DD/YYYY)
- `dateTimeUs` : represents a Date in ISO format and time in 24 hours format (MM/DD/YYYY h:mm:ss) 
- `dateTimeUsAmPm` : represents a Date in ISO format and time in AM/PM format (MM/DD/YYYY h:mm:ss a) 
- `percentComplete` : takes a percentage value (0-100%) and displays a bar following this logic (`red`: < 30%, `grey`: < 70%, `green`: >= 70%)
- `percentCompleteBar` : same as `percentComplete` but uses [Bootstrap - Progress Bar](https://getbootstrap.com/docs/3.3/components/#progress-label) with `%` label.
- `yesNo` : from a `boolean` value, it will display `Yes` or `No` as text