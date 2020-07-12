# Example Methods <br> └ **Fortnite.CosmeticsList(lang)**
* lang [String] - Language -> `"en"`


***

```JavaScript
Fortnite.CosmeticsList("en")
.then(res => {
  console.log(res);
}).catch(err => {
  console.log(err);
});
```

# Result

```JSON 
{
  "status": 200,
  "data": [
    {
      "id": "bannertoken_001_cattus",
      "type": "banner",
      "backendType": "FortBanner",
      "rarity": "uncommon",
      "displayRarity": "Uncommon",
      "backendRarity": "EFortRarity::Uncommon",
      "name": "Monster Team Banner",
      "shortDescription": "Banner",
      "description": "A new icon for your banner. Assign it in the Locker.",
      "set": "Final Showdown",
      "setText": "Part of the Final Showdown set.",
      "series": null,
      "backendSeries": null,
      "images": {
        "smallIcon": {
          "hash": "e91c744a39cbe7f886b015b0ad880d01",
          "url": "https://fortnite-api.com/image/bannertoken_001_cattus/smallicon.png"
        },
        "icon": {
          "hash": "552968f5afd7cb19f94f3f1b4ab159ec",
          "url": "https://fortnite-api.com/image/bannertoken_001_cattus/icon.png"
        },
        "featured": {
          "hash": "2e1b6e73ae5f15d86dfd4605b1150697",
          "url": "https://fortnite-api.com/image/bannertoken_001_cattus/featured.png"
        },
        "background": null,
        "coverArt": null,
        "decal": null
      },
      "variants": null,
      "gameplayTags": [
        "Cosmetics.Set.TeamShowdown",
        "Cosmetics.Source.ItemShop"
      ],
      "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_BannerToken_001_Cattus",
      "definition": null,
      "requiredItemId": null,
      "builtInEmoteId": null,
      "path": "FortniteGame/Content/Athena/Items/BannerToken/BannerToken_001_Cattus",
      "lastUpdate": "2019-11-20T12:48:18Z",
      "added": "2019-11-20T12:48:18Z"
    },
    ... 2585 more items
  ]
}
```