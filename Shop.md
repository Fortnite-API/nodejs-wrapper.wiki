# Example Methods <br> └ **Fortnite.News(lang)**
* lang [String] - Language -> `"en"`


***

```JavaScript
Fortnite.News("en")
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
    "br":{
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
    },
    "stw":{
      "language":"en-US",
      "title":"SaveTheWorldNews",
      "lastModified":"2019-11-21T21:35:22.028Z",
      "messages":[
        {
          "image":"https://cdn2.unrealengine.com/Fortnite/fortnite-game/savetheworldnews/1120/dungeon-1024x512-ae580dde4ecc377b4dcc21b5a89e266c3f6d4278.jpg",
          "hidden":false,
          "messageType":null,
          "type":"CommonUI Simple Message Base",
          "adspace":"NEW!",
          "spotlight":false,
          "title":"Dungeons",
          "body":"Fight monsters, dodge traps and gear up. Descend into the depths and confront a sinister monster."
        },
        {
          "image":"https://cdn2.unrealengine.com/Fortnite/fortnite-game/savetheworldnews/1120/mythicsk-1024x512-92e039fbd366538394442aaac5d4bb8eb27e1007.jpg",
          "hidden":false,
          "messageType":null,
          "type":"CommonUI Simple Message Base",
          "adspace":"NEW!",
          "spotlight":false,
          "title":"Mythic Storm King",
          "body":"Squad up Commanders! If you manage to defeat the Mythic Storm King you'll be rewarded with weapons harnessing the power of the King of the Monsters."
        },
        {
          "image":"https://cdn2.unrealengine.com/Fortnite/fortnite-game/savetheworldnews/1120/razor-1024x512-5b2dfae9d3664c5255a44dddfe74452e1800a423.jpg",
          "hidden":false,
          "messageType":null,
          "type":"CommonUI Simple Message Base",
          "adspace":"BATTLE BREAKERS!",
          "spotlight":false,
          "title":"A new Ninja is coming to Homebase!",
          "body":"Reach level 20 in Battle Breakers and unlock Razor! Download now on the Epic Games Store, the Epic Games App or on iOS."
        }
      ]
    },
    "creative":{
      "language":"en-US",
      "title":"Creativenews",
      "lastModified":"2019-11-29T23:50:07.518Z",
      "messages":[
        {
          "image":"https://cdn2.unrealengine.com/Fortnite/fortnite-game/creativenews/v1111/frosty-1024x512-951e2dcfeca3a913adb5c560b4865001dc2f1ee5.jpg",
          "hidden":false,
          "messageType":null,
          "type":"CommonUI Simple Message Base",
          "adspace":"NEW!",
          "spotlight":false,
          "title":"#FrostyFortnite",
          "body":"Winter is near...\nShare your seasonal creations using #FrostyFortnite for a chance to be featured."
        },
        {
          "image":"https://cdn2.unrealengine.com/Fortnite/fortnite-game/creativenews/v1121/vertex-1024x512-89345c534bc635e9235c7a10486e298eb99fe2b6.jpg",
          "hidden":false,
          "messageType":null,
          "type":"CommonUI Simple Message Base",
          "adspace":null,
          "spotlight":false,
          "title":"From beyond the point of no return.",
          "body":"The Vertex Set -- Available in the Item Shop now!"
        },
        {
          "image":"https://cdn2.unrealengine.com/Fortnite/fortnite-game/creativenews/v1120/map-1024x512-da8d1e2acf3853d9a13ae0d39a869b40b1986ff1.jpg",
          "hidden":false,
          "messageType":null,
          "type":"CommonUI Simple Message Base",
          "adspace":"NEW!",
          "spotlight":false,
          "title":"Map Indicator",
          "body":"Create custom POIs (Points of Interest) for your island that will show on your minimap and Overview map!"
        },
        {
          "image":"https://cdn2.unrealengine.com/Fortnite/fortnite-game/creativenews/v1120/elim-1024x512-fe2b5d2d6a22c20fde2a53e72c14fa9b5e11970d.jpg",
          "hidden":false,
          "messageType":null,
          "type":"CommonUI Simple Message Base",
          "adspace":"NEW!",
          "spotlight":false,
          "title":"Elimination Manager",
          "body":"Allows for more options on what players drop when eliminated."
        },
        {
          "image":"https://cdn2.unrealengine.com/Fortnite/fortnite-game/creativenews/v11/Featured-1024x512-420d180a4ab76ab990ea64c4ed8758605ed6b883.jpg",
          "hidden":false,
          "messageType":null,
          "type":"CommonUI Simple Message Base",
          "adspace":"NEW!",
          "spotlight":false,
          "title":"Featured Hubs",
          "body":"Explore new Featured Hubs built by the community. Try building your own! Submit your creations for the chance to see your Hub take center stage."
        }
      ]
    }
  }
}
```