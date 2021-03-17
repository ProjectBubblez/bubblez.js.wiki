### getUser
To get info from a specific user use the below code, replace "username here" with the username you want to get information from.
```javascript
client.getUser("username here");
```
Return example:
```json
{
  "200": "Found user",
  "username": "Slice",
  "displayname": "Slice",
  "pfp": "https://i.imgur.com/rlN6cZN.jpg",
  "banner": null,
  "coins": "5",
  "rank": "bughunter",
  "eventr": null,
  "patreon": "false",
  "booster": "false",
  "bio": "Hello, i like cheese.",
  "nsfw": "false",
  "ban": null,
  "created_at": "2020-05-26 11:43:49",
  "last_posted": "2021-03-17 19:23:41"
}
```