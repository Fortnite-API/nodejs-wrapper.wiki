# Example Methods <br> └ **Fortnite.CosmeticsSearch(query)**
* query [String] - query -> `All query -> https://Fortnite-api.com/documentation` (Required)


***

```JavaScript
var query = {
  matchMethod: "contains",
  name: "Dab",
  language:"en"
};

Fortnite.CosmeticsSearch(query)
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
    "id":"eid_dab",
    "type":"emote",
    "backendType":"AthenaDance",
    "rarity":"rare",
    "displayRarity":"Rare",
    "backendRarity":"EFortRarity::Rare",
    "name":"Dab",
    "shortDescription":"Emote",
    "description":"Express yourself on the battlefield.",
    "set":null,
    "setText":null,
    "series":null,
    "backendSeries":null,
    "images":{ 
      "smallIcon":{ 
        "hash":"92531318b60145d8991c493e68189f74",
        "url":"https://fortnite-api.com/image/eid_dab/smallicon.png"
      },
      "icon":{ 
        "hash":"9d5f8f6f396737ac94b360c796f662a8",
        "url":"https://fortnite-api.com/image/eid_dab/icon.png"
      },
      "featured":null,
      "background":null,
      "coverArt":null,
      "decal":null
    },
    "variants":null,
    "gameplayTags":[ 
      "Cosmetics.EmoteType.Dance",
      "Cosmetics.Source.ItemShop",
      "Cosmetics.Filter.Season.1"
    ],
    "displayAssetPath":null,
    "definition":null,
    "requiredItemId":null,
    "builtInEmoteId":null,
    "path":"FortniteGame/Content/Athena/Items/Cosmetics/Dances/EID_Dab",
    "lastUpdate":"2019-11-20T12:49:45Z",
    "added":"2019-11-20T12:49:45Z"
  }
}
```