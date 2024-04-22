# ApprovalCreatedEvent v1
## Properties
### ApprovalCreatedEvent 
| Name                  | Type    | Notes                                                                            |
| --------------------- | ------- | -------------------------------------------------------------------------------- |
| MLN                   | string  | The Manufacturer Label Number for which the approval was created                 |
| RecipientEmail        | string  | Email of recipient                                                               |
| DueDate               | Date    | Format: YYYY-MM-DD in UTC                                                        |
| Message               | string  | Custom message to send to the recipient with the approval request                |
| SenderEmail           | string  | The email of the user sending the approval                                       |
| Branded               | bool    | Is the approval branded with company information or is it neutral.               |
| AllowArtworkDownload  | bool    | Can the recipient download the artwork file locally.                             |

## Full sample
```
<?xml version="1.0" encoding="UTF-8"?>
<ApprovalCreatedEvent version="1">
  <MLN>101010</MLN>
  <RecipientEmail>person@somecustomer.com</RecipientEmail>
  <Message>Please make sure to check that the background image is as you'd like!</Message>
  <DueDate>2024-06-28</DueDate>
  <SenderEmail>employee@mycompany.com</SenderEmail>
  <Branded>true</Branded>
  <AllowArtworkDownload>true</Allow1UpDownload>
</ApprovalCreatedEvent>
```

