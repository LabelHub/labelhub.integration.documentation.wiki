# CreatePrepressTaskCommand v1

## Properties
### CreatePrepressTaskCommand 
| Name                | Type    | Required | Default        | Notes                                                                            |
| ------------------- | ------- | -------- | -------------- | -------------------------------------------------------------------------------- |
| description         | string  |          |                |                                                                                  |
| dueDate             | date    |          | (none)         | Format: ???                                                                      |
| assigneeEmail       | string  |          | (none)         | The email must exist as user in LabelHub                                         |
| links               | array   |          |                | List of links to associate with the task. See [Links section](https://github.com/LabelHub/labelhub.integration.documentation/wiki/Create-prepress-task:-Imposition#Label) for details |

### Links

| Name                | Type    | Required | Default   | Notes                                                                                 |
| ------------------- | ------- | -------- | --------- | ------------------------------------------------------------------------------------- |
| labelNoManufacturer | string  |  Yes     |           | Manufacturer labelnumber                                                              |
| row                 | integer |          | `null` | The row to place the artwork in inside the imposition grid. If not specified/null it will be placed in all available rows. See [notes on row/columns](https://github.com/LabelHub/labelhub.integration.documentation/wiki/Entity:-Imposition#notes-on-rows-and-columns-in-imposition-grids) below! |
| column              | integer |          | `null` | The column to place the artwork in inside the imposition grid. If not specified/null it will be placed in all available columns. See [notes on row/columns](https://github.com/LabelHub/labelhub.integration.documentation/wiki/Entity:-Imposition#notes-on-rows-and-columns-in-imposition-grids) below! |
| rotation            | integer |          |          | The rotation in degrees of the label in the cell. Must be either `0`, `90`, `180`, `270` or not specified. If not specified the rotation will use the default rotation of the label. |



## Full sample
```
<?xml version="1.0" encoding="UTF-8"?>
<createprepresstaskcommand version="1">
  <description>stuff</description>
</createprepresstaskcommand>
```


