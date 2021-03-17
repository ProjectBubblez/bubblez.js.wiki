### getTokenUser
Get information about the user bound to the token.
```javascript
client.getTokenUser();
```
Return example:
```json
{
  "200": "Found user",
  "username": "Slice",
  "displayname": "Slice",
  "email": "censored",
  "pfp": "https://i.imgur.com/rlN6cZN.jpg",
  "banner": null,
  "coins": "5",
  "rank": "bughunter",
  "eventr": null,
  "patreon": "false",
  "booster": "false",
  "bio": "Hello, i like cheese.",
  "nsfw": "false",
  "dob": "censored",
  "ban": null,
  "created_at": "2020-05-26 11:43:49",
  "last_posted": "2021-03-17 19:23:41",
  "posts": [
    {
      "postid": "201",
      "username": "Slice",
      "nsfw": "false",
      "content": "Hi canary",
      "from": null,
      "locked": "false",
      "edited": null,
      "post_date": "2020-05-26 11:54:27"
    }
  ],
  "replies": [
    {
      "postid": "220",
      "username": "Slice",
      "nsfw": "false",
      "content": "Hi @darkmatter",
      "from": null,
      "edited": null,
      "reply_date": "2020-05-29 19:16:58"
    }
  ]
}
```