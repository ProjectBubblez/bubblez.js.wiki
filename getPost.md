### getPost
Get info about a post using a postid.
```javascript
client.getPost(1);
```
Return example:
```json
{
  "200": "Found post",
  "postid": "437",
  "username": "Slice",
  "nsfw": "false",
  "content": "@Slice echo Hmm, a bot with commands inside of bubblez?",
  "from": null,
  "locked": "false",
  "edited": null,
  "post_date": "2021-03-17 19:11:31",
  "replies": { "error": "No replies found" }
}
```