# Example Methods <br> └ **Fortnite.NewsBR(lang)**
* lang [String] - Language -> `"en"`


***

```JavaScript
Fortnite.NewsBR("en")
.then(res => {
  console.log(res);
}).catch(err => {
  console.log(err);
});
```

# Result

```JSON 
{
  "status":200,
  "data":{
    "language":"en-US",
    "title":"battleroyalenews",
    "lastModified":"2019-11-29T21:52:44.295Z",
    "messages":[
      {
        "image":"https://cdn2.unrealengine.com/Fortnite/fortnite-game/battleroyalenews/queen_mid-1024x512-bdc716c32be8c6e5d69aa1353ba92e71f2fbe0a9.jpg",
        "hidden":false,
        "messageType":null,
        "type":"CommonUI Simple Message Base",
        "adspace":null,
        "spotlight":false,
        "title":"Autumn Queen Quest",
        "body":"You’re getting close! Jump in, earn points, and win the wrap! Find details at Fortnite.com/news"
      },
      {
        "image":"https://cdn2.unrealengine.com/Fortnite/fortnite-game/battleroyalenews/v1121/power-1024x512-42896f10435b8b48d0f50b140dd6445f2a9e51cc.jpg",
        "hidden":false,
        "messageType":null,
        "type":"CommonUI Simple Message Base",
        "adspace":null,
        "spotlight":false,
        "title":"POWER-LEVELING WEEKEND",
        "body":"Drop in Saturday and Sunday to unlock Supercharged XP! Supercharged XP lets you level up faster and lasts until you burn through it. Good luck, have fun."
      },
      {
        "image":"https://cdn2.unrealengine.com/Fortnite/fortnite-game/battleroyalenews/v42/BR04_MOTD_Shield-1024x512-75eacc957ecc88e76693143b6256ba06159efb76.jpg",
        "hidden":false,
        "messageType":"normal",
        "type":"CommonUI Simple Message Base",
        "adspace":null,
        "spotlight":false,
        "title":"Keep Your Account Secure",
        "body":"Avoid scam sites offering free V-Bucks. Epic will never ask for your password. Enable Two-Factor Authentication to help stay secure!"
      }
    ]
  }
}
```