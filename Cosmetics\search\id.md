# Example Methods <br> └ **Fortnite.CosmeticsSearchByID()**
* lang [String] - Language -> `"en"`


***

```JavaScript
Fortnite.CosmeticsSearchByID("CID_416_Athena_Commando_M_AssassinSuit", "en")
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
    "data": {
        "id": "CID_416_Athena_Commando_M_AssassinSuit",
        "name": "John Wick",
        "description": "Every action has consequences.",
        "type": {
            "value": "outfit",
            "displayValue": "Outfit",
            "backendValue": "AthenaCharacter"
        },
        "rarity": {
            "value": "legendary",
            "displayValue": "Legendary",
            "backendValue": "EFortRarity::Legendary"
        },
        "series": null,
        "set": {
            "value": "John Wick",
            "text": "Part of the John Wick set.",
            "backendValue": "AssassinSuit"
        },
        "introduction": {
            "chapter": "1",
            "season": "9",
            "text": "Introduced in Chapter 1, Season 9.",
            "backendValue": 9
        },
        "images": {
            "smallIcon": "https://fortnite-api.com/images/cosmetics/br/cid_416_athena_commando_m_assassinsuit/smallicon.png",
            "icon": "https://fortnite-api.com/images/cosmetics/br/cid_416_athena_commando_m_assassinsuit/icon.png",
            "featured": "https://fortnite-api.com/images/cosmetics/br/cid_416_athena_commando_m_assassinsuit/featured.png",
            "other": null
        },
        "variants": [{
            "channel": "Parts",
            "type": "STYLE",
            "options": [{
                "tag": "Stage1",
                "name": "DEFAULT",
                "image": "https://fortnite-api.com/images/cosmetics/br/cid_416_athena_commando_m_assassinsuit/variants/parts/stage1.png"
            }, {
                "tag": "Stage2",
                "name": "DAMAGED",
                "image": "https://fortnite-api.com/images/cosmetics/br/cid_416_athena_commando_m_assassinsuit/variants/parts/stage2.png"
            }]
        }],
        "gameplayTags": ["Cosmetics.UserFacingFlags.HasVariants", "Cosmetics.Source.ItemShop", "Cosmetics.Set.AssassinSuit", "Cosmetics.Filter.Season.9"],
        "showcaseVideo": "xkhEc3cl454",
        "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_CID_416_Athena_Commando_M_AssassinSuit",
        "definitionPath": "FortniteGame/Content/Athena/Heroes/HID_416_Athena_Commando_M_AssassinSuit",
        "path": "FortniteGame/Content/Athena/Items/Cosmetics/Characters/CID_416_Athena_Commando_M_AssassinSuit",
        "added": "2019-11-20T12:50:00Z",
        "shopHistory": ["2019-05-16T00:00:00Z", "2019-05-17T00:00:00Z", "2019-05-18T00:00:00Z", "2019-05-19T00:00:00Z", "2019-05-20T00:00:00Z", "2019-05-21T00:00:00Z", "2019-06-28T00:00:00Z", "2019-06-29T00:00:00Z", "2019-12-27T00:00:00Z", "2019-12-28T00:00:00Z"]
    }
}
```