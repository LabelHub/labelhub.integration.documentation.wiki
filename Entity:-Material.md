# Material v2
## Properties
| Name               | Required | Notes                                                         |
| ------------------ | -------- | ------------------------------------------------------------- |
| materialNo         |  Yes     | Primary key                                                   |
| description        |          | Description only visible to the manufacturer                  |
| productDescription |          | Description visible to the brandowner (and the manufacturer)  |

## Sample
```
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<material version="2">
  <materialNo>mat123</materialNo>
  <description>Semicoated paper (seen by manufacturer)</description>
  <productDescription>Awesome paper (seen by customer)</productDescription>
</material>
```