# ApprovalCreatedEvent v1
## Properties
### ApprovalCreatedEvent 
| Name                  | Type    | Notes                                                                            |
| --------------------- | ------- | -------------------------------------------------------------------------------- |
| mln                   | string  | The Manufacturer Label Number for which the approval was created                 |
| recipientEmail        | string  | Email of recipient                                                               |
| dueDate               | Date    | Format: YYYY-MM-DD in UTC                                                        |
| message               | string  | Custom message to send to the recipient with the approval request                |
| senderEmail           | string  | The email of the user sending the approval                                       |
| branded               | bool    | Is the approval branded with company information or is it neutral.               |
| allowArtworkDownload  | bool    | Can the recipient download the artwork file locally.                             |

## Full sample
```
<?xml version="1.0" encoding="UTF-8"?>
<approvalcreatedevent version="1">
  <mln>101010</mln>
  <recipientEmail>person@somecustomer.com</recipientEmail>
  <message>Please make sure to check that the background image is as you'd like!</message>
  <dueDate>2024-06-28</dueDate>
  <senderEmail>employee@mycompany.com</senderEmail>
  <branded>true</branded>
  <allowArtworkDownload>true</allowArtworkDownload>
</approvalcreatedevent>
```

