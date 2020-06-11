### Demo
[Demo Page](https://ghiscoding.github.io/Angular-Slickgrid/#/context) / [Demo Component](/ghiscoding/Angular-Slickgrid/blob/master/src/app/examples/grid-contextmenu.component.ts)

### Description
The Cell Menu and Context Menu are very similar, they have roughly the same structure except that a Cell Menu (commonly used as an Action Menu) is set on a Column Definition and there could be 1 or more Cell Menus. While on the other hand, a Context Menu is defined in the Grid Options and there can be only 1 per grid. The other difference is that a Cell Menu is triggered by a cell click, while the Context Menu is triggered by a mouse right+click. The Context Menu also has couple of built-in commands like the "Copy" (to copy cell content) and the "Export ..." (Excel or Text depending on which one you have enabled) and finally all the Grouping commands when using a grid with Grouping, these built-in commands could be disabled is you wish.

## Cell Menu Usage

##### View
```html
<angular-slickgrid 
    gridId="grid2" 
    [columnDefinitions]="columnDefinitions"
    [gridOptions]="gridOptions" 
    [dataset]="dataset"
    (onAngularGridCreated)="angularGridReady($event)">
</angular-slickgrid>
```

### with Custom Commands 
##### Component
```ts
@Component({
  templateUrl: './grid-example.component.html'
})
export class MyExampleComponent implements OnInit, OnDestroy {
  columnDefinitions: Column[];
  gridOptions: GridOption;
  dataviewObj: any;

  angularGridReady(angularGrid: AngularGridInstance) {
    this.angularGrid = angularGrid;
    this.gridObj = angularGrid.slickGrid;
    this.dataViewObj = angularGrid.dataView;
  }

  /* Define grid Options and Columns */
  defineGrid() {
    this.columnDefinitions = [
      { id: 'firstName', field: 'firstName' },
      {
        id: 'action', name: 'Action', field: 'action', 
        excludeFromExport: true,  formatter: actionFormatter,
        cellMenu: {
          hideCloseButton: false, // (x) on top right corner
          width: 200,

          // you can override the logic of when the menu is usable
          // for example say that we want to show a menu only when then Priority is set to 'High'.
          // Note that this ONLY overrides the usability itself NOT the text displayed in the cell,
          // if you wish to change the cell text (or hide it)
          // then you SHOULD use it in combination with a custom formatter (actionFormatter) and use the same logic in that formatter
          menuUsabilityOverride: (args) => {
            return (args.dataContext.priority === 3); // option 3 is High
          },

          // when using Translate Service, every translation will have the suffix "Key"
          // else use title without the suffix, for example "commandTitle" (no translations) or "commandTitleKey" (with translations)
          commandTitleKey: 'COMMANDS', // optional title, use "commandTitle" when not using Translate
          commandItems: [
            // array of command item objects, you can also use the "positionOrder" that will be used to sort the items in the list
            {
              command: 'command2', title: 'Command 2', positionOrder: 62,
              // you can use the "action" callback and/or use "onCallback" callback from the grid options, they both have the same arguments
              action: (e, args) => {
                console.log(args.dataContext, args.column);
                // action callback.. do something
              },
              // only enable command when the task is not completed
              itemUsabilityOverride: (args) => {
                return !args.dataContext.completed;
              }
            },
            { command: 'command1', title: 'Command 1', cssClass: 'orange', positionOrder: 61 },
            {
              command: 'delete-row', titleKey: 'DELETE_ROW', positionOrder: 64,
              iconCssClass: 'fa fa-times', cssClass: 'red', textCssClass: 'bold',
              // only show command to 'Delete Row' when the task is not completed
              itemVisibilityOverride: (args) => {
                return !args.dataContext.completed;
              }
            },
            // you can pass divider as a string or an object with a boolean (if sorting by position, then use the object)
            // note you should use the "divider" string only when items array is already sorted and positionOrder are not specified
            { divider: true, command: '', positionOrder: 63 },
            // 'divider',

            {
              command: 'help',
              titleKey: 'HELP', // use "title" without translation and "titleKey" with TranslateService
              iconCssClass: 'fa fa-question-circle',
              positionOrder: 66,
            },
            { command: 'something', titleKey: 'DISABLED_COMMAND', disabled: true, positionOrder: 67, }
          ],
       }
    ];

    this.gridOptions = {
      enableCellMenu: true,

      // when using the cellMenu, you can change some of the default options and all use some of the callback methods
      cellMenu: {
        // all the Cell Menu callback methods (except the action callback)
        // are available under the grid options as shown below
        onCommand: (e, args) => this.executeCommand(e, args),        
        onBeforeMenuShow: ((e, args) => {
          // for example, you could select the row that the click originated
          // this.angularGrid.gridService.setSelectedRows([args.row]);
          console.log('Before the Cell Menu is shown', args);
        }),
        onBeforeMenuClose: ((e, args) => console.log('Cell Menu is closing', args)),
      },
    };
  }
}
```

### with Custom Commands & Options Items
Options items are basically a list (only 1 list) of options that are typically pulled from another column that you want to interact with. For example, if you have a column named "Completed", you'll have 2 options (true/false), so your option list will have these 2 options and when the option is changed you could then do an action and also change the "Completed" value. 
##### Component
```ts
@Component({
  templateUrl: './grid-example.component.html'
})
export class MyExampleComponent implements OnInit, OnDestroy {
  columnDefinitions: Column[];
  gridOptions: GridOption;
  dataviewObj: any;

  angularGridReady(angularGrid: AngularGridInstance) {
    this.angularGrid = angularGrid;
    this.gridObj = angularGrid.slickGrid;
    this.dataViewObj = angularGrid.dataView;
  }

  /* Define grid Options and Columns */
  defineGrid() {
    this.columnDefinitions = [
      { id: 'firstName', field: 'firstName' },
      {
        id: 'action', name: 'Action', field: 'action', 
        excludeFromExport: true,  formatter: actionFormatter,
        cellMenu: {
          commandTitle: 'Commands',
          commandItems: [ /** list of commands */ ];

          optionTitle: 'Change Completed Flag',  // or use "optionTitleKey" with Translate Service
          optionItems: [
            { option: true, title: 'True', iconCssClass: 'fa fa-check-square-o' },
            { option: false, title: 'False', iconCssClass: 'fa fa-square-o' },
            {
              option: null, title: 'null', cssClass: 'italic',
              // you can use the "action" callback and/or use "onCallback" callback from the grid options, they both have the same arguments
              action: (e, args) => {
                // action callback.. do something
              },
              // only enable Action menu when the Priority is set to High
              itemUsabilityOverride: (args) => {
                return (args.dataContext.priority === 3);
              },
              // only show command to 'Delete Row' when the task is not completed
              itemVisibilityOverride: (args) => {
                return !args.dataContext.completed;
              }
            },
          ]
        }
    ];

    this.gridOptions = {
      enableCellMenu: true,

      // when using the cellMenu, you can change some of the default options and all use some of the callback methods
      cellMenu: {
        // all the Cell Menu callback methods (except the action callback)
        // are available under the grid options as shown below
        onCommand: (e, args) => this.executeCommand(e, args),
        onOptionSelected: (e, args) => {
          // change "Completed" property with new option selected from the Cell Menu
          const dataContext = args && args.dataContext;
          if (dataContext && dataContext.hasOwnProperty('completed')) {
            dataContext.completed = args.item.option;
            this.angularGrid.gridService.updateItem(dataContext);
          }
        },
        onBeforeMenuShow: ((e, args) => {
          // for example, you could select the row that the click originated
          // this.angularGrid.gridService.setSelectedRows([args.row]);
          console.log('Before the Cell Menu is shown', args);
        }),
        onBeforeMenuClose: ((e, args) => console.log('Cell Menu is closing', args)),
      },
    };
  }
}
```

## Context Menu Usage
### with Custom Commands 
##### Component
```ts
@Component({
  templateUrl: './grid-example.component.html'
})
export class MyExampleComponent implements OnInit, OnDestroy {
  columnDefinitions: Column[];
  gridOptions: GridOption;
  dataviewObj: any;

  angularGridReady(angularGrid: AngularGridInstance) {
    this.angularGrid = angularGrid;
    this.gridObj = angularGrid.slickGrid;
    this.dataViewObj = angularGrid.dataView;
  }

  /* Define grid Options and Columns */
  defineGrid() {
    this.columnDefinitions = [
      { id: 'firstName', field: 'firstName' },
    ];

    this.gridOptions = {
      enableContextMenu: true,

      // when using the cellMenu, you can change some of the default options and all use some of the callback methods
      contextMenu: {
        hideCloseButton: false,
        width: 200,
        // optionally and conditionally define when the the menu is usable,
        // this should be used with a custom formatter to show/hide/disable the menu
        menuUsabilityOverride: (args) => {
          const dataContext = args && args.dataContext;
          return (dataContext.id < 21); // say we want to display the menu only from Task 0 to 20
        },
        // which column to show the command list? when not defined it will be shown over all columns
        commandShownOverColumnIds: ['id', 'title', 'percentComplete', 'start', 'finish', 'completed' /*, 'priority', 'action' */],

        commandTitle: 'Commands', // or use "commandTitleKey" with Translate Service
        commandItems: [
          { divider: true, command: '', positionOrder: 61 },
          { command: 'delete-row', title: 'Delete Row', iconCssClass: 'fa fa-times', cssClass: 'red', textCssClass: 'bold', positionOrder: 62 },
          // you can pass divider as a string or an object with a boolean (if sorting by position, then use the object)
          // note you should use the "divider" string only when items array is already sorted and positionOrder are not specified
          // 'divider',
          { divider: true, command: '', positionOrder: 63 },
          {
            command: 'help', title: 'Help', iconCssClass: 'fa fa-question-circle', positionOrder: 64,
            // you can use the 'action' callback and/or subscribe to the 'onCallback' event, they both have the same arguments
            action: (e, args) => {
              // action callback.. do something
            },
            // only show command to 'Help' when the task is Not Completed
            itemVisibilityOverride: (args) => {
              const dataContext = args && args.dataContext;
              return (!dataContext.completed);
            }
          },
          { command: 'something', title: 'Disabled Command', disabled: true, positionOrder: 65 },
        ],



      commandTitle: 'Commands', // this title is optional, you could also use "commandTitleKey" when using Translate Service
      commandItems: [
        { divider: true, command: '', positionOrder: 61 },
        { command: 'delete-row', titleKey: 'DELETE_ROW', iconCssClass: 'fa fa-times', cssClass: 'red', textCssClass: 'bold', positionOrder: 62 },
        // you can pass divider as a string or an object with a boolean (if sorting by position, then use the object)
        // note you should use the "divider" string only when items array is already sorted and positionOrder are not specified
        // 'divider',
        { divider: true, command: '', positionOrder: 63 },
        {
          command: 'help', titleKey: 'HELP', iconCssClass: 'fa fa-question-circle', positionOrder: 64,
          // you can use the 'action' callback and/or subscribe to the 'onCallback' event, they both have the same arguments
          action: (e, args) => {
            // action callback.. do something
          },
          // only show command to 'Help' when the task is Not Completed
          itemVisibilityOverride: (args) => {
            const dataContext = args && args.dataContext;
            return (!dataContext.completed);
          }
        },
        { command: 'something', titleKey: 'DISABLED_COMMAND', disabled: true, positionOrder: 65 },
      ],

      // subscribe to Context Menu events
      onBeforeMenuShow: ((e, args) => {
        // for example, you could select the row it was clicked with
        // grid.setSelectedRows([args.row]); // select the entire row
        this.angularGrid.slickGrid.setActiveCell(args.row, args.cell, false); // select the cell that the click originated
        console.log('Before the global Context Menu is shown', args);
      }),
      onBeforeMenuClose: ((e, args) => console.log('Global Context Menu is closing', args)),

      // subscribe to Context Menu onCommand event (or use the action callback on each command)
      onCommand: ((e, args) => this.executeCommand(e, args)),

      // subscribe to Context Menu onOptionSelected event (or use the action callback on each option)
      onOptionSelected: ((e, args) => {
        // change Priority
        const dataContext = args && args.dataContext;
        if (dataContext && dataContext.hasOwnProperty('priority')) {
          dataContext.priority = args.item.option;
          this.angularGrid.gridService.updateItem(dataContext);
        }
      }),
    }
  }
}
```

### with Custom Commands & Options Items
Options items are basically a list (only 1 list) of options that are typically pulled from another column that you want to interact with. For example, if you have a column named "Completed", you'll have 2 options (true/false), so your option list will have these 2 options and when the option is changed you could then do an action and also change the "Completed" value. 
##### Component
```ts
@Component({
  templateUrl: './grid-example.component.html'
})
export class MyExampleComponent implements OnInit, OnDestroy {
  columnDefinitions: Column[];
  gridOptions: GridOption;
  dataviewObj: any;

  angularGridReady(angularGrid: AngularGridInstance) {
    this.angularGrid = angularGrid;
    this.gridObj = angularGrid.slickGrid;
    this.dataViewObj = angularGrid.dataView;
  }

  /* Define grid Options and Columns */
  defineGrid() {
    this.columnDefinitions = [
      { id: 'firstName', field: 'firstName' },
    ];

    this.gridOptions = {
      enableContextMenu: true,

      // when using the cellMenu, you can change some of the default options and all use some of the callback methods
      contextMenu: {
        commandTitleKey: 'COMMANDS', // this title is optional, you could also use "commandTitle" when not using Translate
        commandItems: [ /** commands list... */ ],

        // Options allows you to edit a column from an option chose a list
        // for example, changing the Priority value
        // you can also optionally define an array of column ids that you wish to display this option list (when not defined it will show over all columns)
        optionTitleKey: 'CHANGE_PRIORITY',
        optionShownOverColumnIds: ['priority'], // optional, when defined it will only show over the columns (column id) defined in the array
        optionItems: [
          {
             option: 0, title: 'n/a', textCssClass: 'italic',
            // only enable this option when the task is Not Completed
            itemUsabilityOverride: (args) => {
              const dataContext = args && args.dataContext;
              return (!dataContext.completed);
            },
            // you can use the 'action' callback and/or subscribe to the 'onCallback' event, they both have the same arguments
            action: (e, args) => {
              // action callback.. do something
            },
          },
          { option: 1, iconCssClass: 'fa fa-star-o yellow', titleKey: 'LOW' },
          { option: 2, iconCssClass: 'fa fa-star-half-o orange', titleKey: 'MEDIUM' },
          { option: 3, iconCssClass: 'fa fa-star red', titleKey: 'HIGH' },
          // you can pass divider as a string or an object with a boolean (if sorting by position, then use the object)
          // note you should use the "divider" string only when items array is already sorted and positionOrder are not specified
          'divider',
          // { divider: true, option: '', positionOrder: 3 },
          {
            option: 4, title: 'Extreme', iconCssClass: 'fa fa-fire', disabled: true,
            // only shown when the task is Not Completed
            itemVisibilityOverride: (args) => {
              const dataContext = args && args.dataContext;
              return (!dataContext.completed);
            }
          },
        ],
        // subscribe to Context Menu
        onBeforeMenuShow: ((e, args) => {
          // for example, you could select the row it was clicked with
          // grid.setSelectedRows([args.row]); // select the entire row
          this.angularGrid.slickGrid.setActiveCell(args.row, args.cell, false); // select the cell that the click originated
          console.log('Before the global Context Menu is shown', args);
        }),
        onBeforeMenuClose: ((e, args) => console.log('Global Context Menu is closing', args)),

        // subscribe to Context Menu onCommand event (or use the action callback on each command)
        onCommand: ((e, args) => this.executeCommand(e, args)),

        // subscribe to Context Menu onOptionSelected event (or use the action callback on each option)
        onOptionSelected: ((e, args) => {
          // change Priority
          const dataContext = args && args.dataContext;
          if (dataContext && dataContext.hasOwnProperty('priority')) {
            dataContext.priority = args.item.option;
            this.angularGrid.gridService.updateItem(dataContext);
          }
        }),
      }
    }
  }
}
```