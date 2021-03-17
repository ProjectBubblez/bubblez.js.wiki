### login
Check if your token is valid and then set the token for being used in the apirequests.
Without running this command successfully all api requests will fail due to invalid token.
This function itself does not return any data, it does emit the ready even and will send basic user data with that.
```javascript
client.login("token here");
```
Example emit return data:
```json
{
  "200": "Found Token",
  "username": "Slice",
  "receivedtoken": "censored",
  "senttoken": "censored"
}
```