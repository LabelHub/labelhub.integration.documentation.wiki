# ExportLabelsActiveArtwork1UpCommand v1
## Properties
### ExportLabelsActiveArtwork1UpCommand
| Name   | Type  | Required | Default | Notes                                                                                                                                                     |
|--------|-------|----------|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| labels | array | Yes      |         | List of relevant labels. The command will export a PDF file of the active artwork 1UP for each label in the list. See [label section](#label) for details |

### Label

| Name                | Type    | Required | Default | Notes                                                                                                                                                                                                                                                                                                 |
|---------------------|---------|----------|---------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| labelNoManufacturer | string  | Yes      |         | Manufacturer labelnumber                                                                                                                                                                                                                                                                              |


## Full sample
```
<?xml version="1.0" encoding="UTF-8"?>
<exportlabelsactiveartwork1upcommand version="1">
  <labels>
    <label>
      <labelNoManufacturer>101010</labelNoManufacturer>
    </label>
    <label>
      <labelNoManufacturer>101010</labelNoManufacturer>
    </label>
    ...
  </labels>
</exportlabelsactiveartwork1upcommand>
```
