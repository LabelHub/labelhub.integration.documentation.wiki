# CreatePrepressTaskCommand v1

## Properties
### CreatePrepressTaskCommand 
| Name                | Type    | Required | Default        | Notes                                                                            |
| ------------------- | ------- | -------- | -------------- | -------------------------------------------------------------------------------- |
| description         | string  |          | (empty)        |                                                                                  |
| dueDate             | date?   |          | (none/`null`)  | Format: ISO_8601(e.g YYYY-MM-DD). UTC assumed if not specified!                  |
| assigneeEmail       | string? |          | (none/`null`)  | The email must exist as user in LabelHub                                         |
| brandOwnerNo        | string? |          | (none/`null`)  | The brandowner number, which must exist in LabelHub and must match ALL links!    |
| links               | array   |          | (none)         | List of links to associate with the task. See [Links section](https://github.com/LabelHub/labelhub.integration.documentation/wiki/Command:-Create-prepress-task#links) for details |

### Links

| Name                | Type    | Required | Default   | Notes                                                                                 |
| ------------------- | ------- | -------- | --------- | ------------------------------------------------------------------------------------- |
| linkType            | string  |  Yes     |           | Possible types: `labelno`                                                             |
| identifier          | string  |  Yes     |           | The identifier key for the given type, e.g. "MLN" for linktype "labelno"              |

Note that the brandowner must match between the task and ALL links. 


## Full sample
```
<?xml version="1.0" encoding="UTF-8"?>
<createprepresstaskcommand version="1">
  <description>stuff</description>
  <dueDate>2025-08-21</dueDate>
  <assigneeEmail>some_employee@manufacturer.com</assigneeEmail>
  <brandOwnerNo>cust1234</brandOwnerNo>
  <links>
    <link>
      <linkType>labelno</linkType>
      <identifier>101010</identifier>
    </link>
  </links> 
</createprepresstaskcommand>
```


