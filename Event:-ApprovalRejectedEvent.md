# ApprovalRejectedEvent v1
## Properties
### ApprovalRejectedEvent 
| Name                | Type    | Notes                                                                            |
| ------------------- | ------- | -------------------------------------------------------------------------------- |
| MLN                 | string  | The Manufacturer Label Number of the approval that was just rejected             |
| Reason              | string  | Reason from the recipient for the rejection. Optional and can be empty.          |

## Full sample
```
<?xml version="1.0" encoding="UTF-8"?>
<ApprovalRejectedEvent version="1">
  <MLN>101010</MLN>
  <Reason>The red color should be blue</Reason>
</ApprovalRejectedEvent>
```

