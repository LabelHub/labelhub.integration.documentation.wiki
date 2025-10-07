## Metadata on entities
LabelHub supports generic metadata on entities. These can be added in an XML import and will automatically be added to the entity after it has been create/updated. Metadata consists of a type, a key and a value(s). Depending on the type of metadata there can be requirements to the contents of the value. 

### Properties

| Name                | Type      | Required | Default   | Notes                                                                                 |
| ------------------- | --------- | -------- | --------- | ------------------------------------------------------------------------------------- |
| key                 | string    |  Yes     |           | A unique key for the metadata, the same key can only exist once per entity            |
| values              | string[]  |  Yes     |           | Note that this can be a list of values, so even a single value must be specified as an array |
| type                | enum      |          | `MetaDataType_Text`         |              |
| behaviour           | enum      |          | `MetaDataBehaviour_Indexed` |              |

## Sample
### Metadata in Label-entity
```
<?xml version="1.0" encoding="UTF-8"?>
<label version="6">
  <labelNoManufacturer>lbl123</labelNoManufacturer>
  ...
  <metadata>
    <metadata>
      <key>InternalIDs</key>
      <values>
        <value>1234</value>
        <value>PPT-1234</value>
      </values>
    </metadata>
    <metadata>
      <key>CustReference</key>
      <values>
        <value>PO8474</value>
      </values>
    </metadata>
  </metadata> 
</label>
```
### Metadata in Imposition-entity
```
<?xml version="1.0" encoding="UTF-8"?>
<imposecommand version="1">
  <identifier>order_123</identifier>
  ...
  <labels>
    <label>
      <labelNoManufacturer>101010</labelNoManufacturer>
      <row>0</row>
      <column>1</column>
      <rotation>90</rotation>
    </label>
    ...
  </labels>
  <metadata>
    <metadata>
      <key>InternalIDs</key>
      <values>
        <value>1234</value>
        <value>PPT-1234</value>
      </values>
    </metadata>
    <metadata>
      <key>SomeReference</key>
      <values>
        <value>PO8474</value>
      </values>
    </metadata>
  </metadata> 
</imposecommand>
```
