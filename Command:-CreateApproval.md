# CreateApprovalCommand v1
Note: If an existing approval on the same label exists, it will be cancelled and a new approval will be generated with the information in the CreateApprovalCommand.
## Properties
### CreateApprovalCommand
| Name                | Type    | Required | Default        | Notes                                                                            |
| ------------------- | ------- | -------- | -------------- | -------------------------------------------------------------------------------- |
| MLN                 | string  |  Yes     |                | The Manufacturer Label Number for which to create the approval. The current artwork(the latest) on the MLN will be used for creating the approval process |
| RecipientEmail      | string  |  Yes     |                | Email of recipient of the approval process                                       |
| DueDate             | Date    |  Yes     |                | Format: YYYY-MM-DD, must be UTC!                                                 |
| Message             | string  |          |                | Custom message to send to the recipient with the approval request                |
| SenderEmail         | string  |          | (current user) | Defaults to the user creating the approval. The email must exist as user in LabelHub! Otherwise it will automatic fallback to the creator user which usually will be a custom integration user. |
| Branded             | bool    |          | True            | Should mail be sent to user with or without any company branding. This also applies to the webinterface when the user views the list of approvals. This defaults to manufacturer setting which is usually "yes", refer to LabelHub support to change the default. |
| AllowArtworkDownload    | bool    |          | False            | Should the recipient be able to download the artwork file locally. This defaults to the manufacturer setting which is usually "yes", refer to LabelHub support to change the default                                                   |

## Full sample
```
<?xml version="1.0" encoding="UTF-8"?>
<CreateApprovalCommand version="1">
  <MLN>101010</MLN>
  <RecipientEmail>person@somecustomer.com</RecipientEmail>
  <Message>Please make sure to check that the background image is as you'd like!</Message>
  <DueDate>2024-06-28</DueDate>
  <SenderEmail>employee@mycompany.com</SenderEmail>
  <Branded>true</Branded>
  <AllowArtworkDownload>true</AllowArtworkDownload>
</CreateApprovalCommand>
```

## Minimum sample
```
<?xml version="1.0" encoding="UTF-8"?>
<CreateApprovalCommand version="1">
  <MLN>101010</MLN>
  <RecipientEmail>person@somecustomer.com</RecipientEmail>
  <DueDate>2024-06-28</DueDate>
</CreateApprovalCommand>
```


