### reply
To send a reply use the below code, replace "1" with the postid and "reply here" with the reply you want to send.
Options are optional.  
Valid options are:  
from (string): Shows behind the send date on a post.
```javascript
client.reply(1, "reply here", { options });
```
Return example:
```json
{
  "200": "reply sent",
  "reply": "Test",
  "postid": "444",
  "from": null
}
```