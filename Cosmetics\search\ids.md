# Example Methods <br> └ **Fortnite.CosmeticsSearchIds(query,lang)**
* query [String] - IDS  -> `"eid_dab","eid_deepdab",...` (Required)
* lang [String] - Language -> `"en"` (Optional)


***

```JavaScript
var query = [
  "eid_dab",
  "eid_deepdab",
  "CID_398_Athena_Commando_M_TreasureHunterFashion",
  "CID_397_Athena_Commando_F_TreasureHunterFashion"
];

Fortnite.CosmeticsSearchIds(query,"en")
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
  "data":[
    {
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
      "images":[
        "Object"
      ],
      "variants":null,
      "gameplayTags":[
        "Array"
      ],
      "displayAssetPath":null,
      "definition":null,
      "requiredItemId":null,
      "builtInEmoteId":null,
      "path":"FortniteGame/Content/Athena/Items/Cosmetics/Dances/EID_Dab",
      "lastUpdate":"2019-11-20T12:49:45Z",
      "added":"2019-11-20T12:49:45Z"
    },
    {
      "id":"eid_deepdab",
      "type":"emote",
      "backendType":"AthenaDance",
      "rarity":"uncommon",
      "displayRarity":"Uncommon",
      "backendRarity":"EFortRarity::Uncommon",
      "name":"Deep Dab",
      "shortDescription":"Emote",
      "description":"Bring 'em down to your level.",
      "set":null,
      "setText":null,
      "series":null,
      "backendSeries":null,
      "images":[
        "Object"
      ],
      "variants":null,
      "gameplayTags":[
        "Array"
      ],
      "displayAssetPath":null,
      "definition":null,
      "requiredItemId":null,
      "builtInEmoteId":null,
      "path":"FortniteGame/Content/Athena/Items/Cosmetics/Dances/EID_DeepDab",
      "lastUpdate":"2019-11-20T12:49:45Z",
      "added":"2019-11-20T12:49:45Z"
    },
    {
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
      "images":[
        "Object"
      ],
      "variants":null,
      "gameplayTags":[
        "Array"
      ],
      "displayAssetPath":"FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_CID_398_Athena_Commando_M_TreasureHunterFashion",
      "definition":"hid_398_athena_commando_m_treasurehunterfashion",
      "requiredItemId":null,
      "builtInEmoteId":null,
      "path":"FortniteGame/Content/Athena/Items/Cosmetics/Characters/CID_398_Athena_Commando_M_TreasureHunterFashion",
      "lastUpdate":"2019-11-20T12:50:01Z",
      "added":"2019-11-20T12:50:01Z"
    },
    {
      "id":"cid_397_athena_commando_f_treasurehunterfashion",
      "type":"outfit",
      "backendType":"AthenaCharacter",
      "rarity":"uncommon",
      "displayRarity":"Uncommon",
      "backendRarity":"EFortRarity::Uncommon",
      "name":"Aura",
      "shortDescription":"Outfit",
      "description":"Get the goods in style.",
      "set":null,
      "setText":null,
      "series":null,
      "backendSeries":null,
      "images":[
        "Object"
      ],
      "variants":null,
      "gameplayTags":[
        "Array"
      ],
      "displayAssetPath":"FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_CID_397_Athena_Commando_F_TreasureHunterFashion",
      "definition":"hid_397_athena_commando_f_treasurehunterfashion",
      "requiredItemId":null,
      "builtInEmoteId":null,
      "path":"FortniteGame/Content/Athena/Items/Cosmetics/Characters/CID_397_Athena_Commando_F_TreasureHunterFashion",
      "lastUpdate":"2019-11-20T12:50:02Z",
      "added":"2019-11-20T12:50:02Z"
    }
  ]
}
```