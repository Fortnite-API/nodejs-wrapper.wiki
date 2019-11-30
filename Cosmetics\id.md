# Example Methods <br> └ **Fortnite.CosmeticsId(id,lang)**
* id [String] - ID  -> `"CID_398_Athena_Commando_M_TreasureHunterFashion"` (Required)
* lang [String] - Language -> `"en"` (Optional)


***

```JavaScript
Fortnite.CosmeticsId("CID_398_Athena_Commando_M_TreasureHunterFashion","en")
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
    "id":"cid_398_athena_commando_m_treasurehunterfashion",
    "type":"outfit",
    "backendType":"AthenaCharacter",
    "rarity":"uncommon",
    "displayRarity":"Uncommon",
    "backendRarity":"EFortRarity::Uncommon",
    "name":"Guild",
    "shortDescription":"Outfit",
    "description":"On the path to riches.",
    "set":null,
    "setText":null,
    "series":null,
    "backendSeries":null,
    "images":{
      "smallIcon":{
        "hash":"f90c17a213382a10e76dd5d3ef6976d8",
        "url":"https://fortnite-api.com/image/cid_398_athena_commando_m_treasurehunterfashion/smallicon.png"
      },
      "icon":{
        "hash":"d7a4da01225e2c42fe8ff34878efc192",
        "url":"https://fortnite-api.com/image/cid_398_athena_commando_m_treasurehunterfashion/icon.png"
      },
      "featured":{
        "hash":"da471a0eb3f517279336216b91058ef9",
        "url":"https://fortnite-api.com/image/cid_398_athena_commando_m_treasurehunterfashion/featured.png"
      },
      "background":null,
      "coverArt":null,
      "decal":null
    },
    "variants":null,
    "gameplayTags":[
      "Cosmetics.Source.ItemShop",
      "Cosmetics.Filter.Season.8"
    ],
    "displayAssetPath":"FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_CID_398_Athena_Commando_M_TreasureHunterFashion",
    "definition":"hid_398_athena_commando_m_treasurehunterfashion",
    "requiredItemId":null,
    "builtInEmoteId":null,
    "path":"FortniteGame/Content/Athena/Items/Cosmetics/Characters/CID_398_Athena_Commando_M_TreasureHunterFashion",
    "lastUpdate":"2019-11-20T12:50:01Z",
    "added":"2019-11-20T12:50:01Z"
  }
}
```