# Example Methods <br> └ **Fortnite.NewsSTW(lang)**
* lang [String] - Language -> `"en"`


***

```JavaScript
Fortnite.NewsSTW("en")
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
  }
}
```