### Description
Select (dropdown) filter is useful when we want to filter the grid with 1 defined selection.

### How to use Select Filter
Simply call the `editor` in your column definition with the `Editors` you want, as for example (`editor: Editors.text`). Here is an example with a full column definition: 
```javascript 
// define you columns, in this demo Effort Driven will use a Select Filter
this.columnDefinitions = [      
  { id: 'title', name: 'Title', field: 'title' },
  { id: 'description', name: 'Description', field: 'description', filterable: true },
  { id: 'effort-driven', name: 'Effort Driven', field: 'effortDriven', 
    formatter: Formatters.checkmark, 
    type: FieldType.boolean,
    filterable: true,
    filter: {
       searchTerm: '', // default selection
       type: FormElementType.select,
       selectOptions: [ { value: '', label: '' }, { value: true, label: 'true' }, { value: false, label: 'false' } ]
   }
];

// you also need to enable the filters in the Grid Options
this.gridOptions = {
   enableFiltering: true
};
```

### How to add Translation?
#### LabelKey
For the Select (dropdown) filter, you can fill in the "labelKey" property, if found it will translate it right away. If no `labelKey` is provided nothing will be translated (unless you have `enableTranslateLabel` set to true), else it will use "label"
```javascript 
// define you columns, in this demo Effort Driven will use a Select Filter
this.columnDefinitions = [      
  { id: 'effort-driven', name: 'Effort Driven', field: 'effortDriven', 
    formatter: Formatters.checkmark, 
    type: FieldType.boolean,
    filterable: true,
    filter: {
       searchTerm: '', // default selection
       type: FormElementType.select,
       selectOptions: [ { value: '', label: '' }, { value: true, labelKey: 'TRUE' }, { value: false, label: 'FALSE' } ]
   }
];
```

#### enableTranslateLabel
You could also use the `enableTranslateLabel` which will translate regardless of the label key name (so it could be used with `label`, `labelKey` or even a `customStructure` label).
```javascript 
// define you columns, in this demo Effort Driven will use a Select Filter
this.columnDefinitions = [      
  { id: 'effort-driven', name: 'Effort Driven', field: 'effortDriven', 
    formatter: Formatters.checkmark, 
    type: FieldType.boolean,
    filterable: true,
    filter: {
       enableTranslateLabel: true,
       searchTerm: '', // default selection
       type: FormElementType.select,
       selectOptions: [ { value: '', label: '' }, { value: true, label: 'true' }, { value: false, label: 'false' } ]
   }
];
```

What if your select options have totally different value/label pair? In this case, you can use the customStructure: { label: 'customLabel', value: 'customValue'} to change the property name(s) to use.'
What if you want to use "customStructure" and translation? Simply pass this flag enableTranslateLabel: true

#### Editor Output Type
You could also define an `outputType` to an inline editor. The only built-in Editor with this functionality for now is the `dateEditor`. For example, on a date field, we can call this `outputType: fieldType.dateIso` (by default it uses `dateUtc` as the output):
```javascript
this.columnDefinitions = [  
 { id: 'start', name: 'Start', field: 'start', type: FieldType.date, editor: Editors.date, outputType: fieldType.dateIso }
];
```

