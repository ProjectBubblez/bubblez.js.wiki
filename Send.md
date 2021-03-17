### send
Send a post to bubblez.
Options are optional.  
Valid options are:  
locked (true/false, standard is false): If the post is locked, no-one can reply to the message.  
from (string): Shows behind the send date on a post.
```javascript
client.send("message here", { options });
```
Return example:
```json
{
  "200": "message sent",
  "post": "Test",
  "from": null,
  "locked": "false",
  "postid": 444
}
```