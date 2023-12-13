# Imposition v1
## Properties
### Imposition
| Name                | Type    | Required | Default   | Notes                                                                                 |
| ------------------- | ------- | -------- | --------- | ------------------------------------------------------------------------------------- |
| identifier          | string  |  Yes     |           | Identification of the final imposition                                                |
| machineNo           | string  |          |           | The idenfication of the machine this imposition is designated for. If not specified, labelhub will assume the default machine settings. |
| dieNo               | string  |          |           | The idenficiation of die to be used for this imposition. If none is specified, a virtual die is assumed. In such case it is very important to specify all cell-details below. |
| cellWidth           | decimal |          | (die)     | The width of each cell in the imposition grid.                                        |
| cellHeight          | decimal |          | (die)     | The height of each cell in the imposition grid.                                       |
| cellDistanceAcross  | decimal |          | (die)     | The horisontal distance/gap between each cell in the imposition grid                  |
| cellDistanceForward | decimal |          | (die)     | The vertical distance/gap between each cell in the imposition grid                    |
| cellCountAcross     | integer |          | (die)     | Number of labels horisontal on the imposition grid                                    |
| cellCountForward    | integer |          | (die)     | Number of labels vertical on the imposition grid                                      |
| clipBleed           | decimal |          | (setting) | The amount of bleed to keep on each cell. Defaults to manufacturer setting, usually 1mm |
| sheetOffset         | decimal |          | (machine) | The offset on the grid. Defaults to the setting on the machine, but can be overriden |
| labels              | array   |  Yes     |           | List of labels to impose. See label section for details |

### Label

| Name                | Type    | Required | Default   | Notes                                                                                 |
| ------------------- | ------- | -------- | --------- | ------------------------------------------------------------------------------------- |
| labelNoManufacturer | string  |  Yes     |           | Manufacturer labelnumber                                                              |
| row                 | integer |          | `null` | The row to place the artwork in inside the imposition grid. If not specified/null it will be placed in all available rows |
| column              | integer |          | `null` | The column to place the artwork in inside the imposition grid. If not specified/null it will be placed in all available columns |
| rotation            | integer |          |          | The rotation in degrees of the label in the cell. Must be either `0`, `90`, `180`, `270` or not specified. If not specified the rotation will use the default rotation of the label. |


## Full sample
```
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<imposition version="1">
  <identifier>order_123</identifier>
  <machineNo>1</machineNo>
  <dieNo>D1004</dieNo>
  <cellWidth>100.5</cellWidth>
  <cellHeight>80</cellHeight>
  <cellDistanceAcross>3</cellDistanceAcross>
  <cellDistanceForward>3</cellDistanceForward>
  <cellCountAcross>4</cellCountAcross>
  <cellCountForward>3</cellCountForward>
  <clipBleed>1.25</clipBleed>
  <sheetOffset>7.5</sheetOffset>
  <labels>
</labels>
</imposition >
```

## Minimum sample using die for details on grid
```
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<imposition version="1">
  <identifier>order_123</identifier>
  <machineNo>1</machineNo>
  <dieNo>D1004</dieNo>
  <labels>
  </labels>
</imposition >
```

## Minimum sample with a virtual die(e.g. for laser cutting)
```
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<imposition version="1">
  <identifier>order_123</identifier>
  <machineNo>1</machineNo>
  <cellWidth>100.5</cellWidth>
  <cellHeight>80</cellHeight>
  <cellDistanceAcross>3</cellDistanceAcross>
  <cellDistanceForward>3</cellDistanceForward>
  <cellCountAcross>4</cellCountAcross>
  <cellCountForward>3</cellCountForward>
  <labels>
  </labels>
</imposition >
```

