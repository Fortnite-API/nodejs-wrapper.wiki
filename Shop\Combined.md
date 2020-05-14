# Example Methods <br> └ **Fortnite.ShopCombined(lang)**
* lang [String] - Language -> `"en"`


***

```JavaScript
Fortnite.ShopCombined("en")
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
        "hash": "3d2caaaf5fc0bb96e4471571cae5ca6fe2fbc0e5",
        "date": "2020-05-14T00:00:00Z",
        "featured": {
            "name": "Featured",
            "entries": [{
                "regularPrice": 2000,
                "finalPrice": 2000,
                "bundle": null,
                "banner": {
                    "value": "New Style!",
                    "backendValue": "NewStyle"
                },
                "giftable": true,
                "refundable": true,
                "sortPriority": -1,
                "categories": ["Panel 1"],
                "devName": "[VIRTUAL]1 x Oro, 1 x Radiant Mantle for 2000 MtxCurrency",
                "offerId": "v2:/b68a8c6f36d59e8c9bf14d4c512c99401c561bc975f469ee2bd8a5ce55cddf1d",
                "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_CID_675_Athena_Commando_M_TheGoldenSkeleton",
                "items": [{
                    "id": "CID_675_Athena_Commando_M_TheGoldenSkeleton",
                    "name": "Oro",
                    "description": "Golden treasure, an eternal obsession.",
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
                        "value": "Midas' Revenge",
                        "text": "Part of the Midas' Revenge set.",
                        "backendValue": "GoldScore"
                    },
                    "introduction": {
                        "chapter": "2",
                        "season": "2",
                        "text": "Introduced in Chapter 2, Season 2.",
                        "backendValue": 12
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/cid_675_athena_commando_m_thegoldenskeleton/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/cid_675_athena_commando_m_thegoldenskeleton/icon.png",
                        "featured": "https://fortnite-api.com/images/cosmetics/br/cid_675_athena_commando_m_thegoldenskeleton/featured.png",
                        "other": null
                    },
                    "variants": [{
                        "channel": "Parts",
                        "type": "STYLE",
                        "options": [{
                            "tag": "Stage1",
                            "name": "GOLDEN KING",
                            "image": "https://fortnite-api.com/images/cosmetics/br/cid_675_athena_commando_m_thegoldenskeleton/variants/parts/stage1.png"
                        }, {
                            "tag": "Stage2",
                            "name": "NO GLOW",
                            "image": "https://fortnite-api.com/images/cosmetics/br/cid_675_athena_commando_m_thegoldenskeleton/variants/parts/stage2.png"
                        }, {
                            "tag": "Stage3",
                            "name": "SKELETON KING",
                            "image": "https://fortnite-api.com/images/cosmetics/br/cid_675_athena_commando_m_thegoldenskeleton/variants/parts/stage3.png"
                        }]
                    }],
                    "gameplayTags": ["Cosmetics.Source.ItemShop", "Cosmetics.UserFacingFlags.HasVariants", "Cosmetics.Filter.Season.12", "Cosmetics.Set.GoldScore"],
                    "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_CID_675_Athena_Commando_M_TheGoldenSkeleton",
                    "definitionPath": "FortniteGame/Content/Athena/Heroes/HID_675_Athena_Commando_M_TheGoldenSkeleton",
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Characters/CID_675_Athena_Commando_M_TheGoldenSkeleton",
                    "added": "2020-01-15T09:35:51Z",
                    "shopHistory": ["2020-03-25T00:00:00Z", "2020-03-26T00:00:00Z", "2020-03-27T00:00:00Z", "2020-03-28T00:00:00Z", "2020-03-29T00:00:00Z", "2020-03-30T00:00:00Z", "2020-03-31T00:00:00Z", "2020-05-14T00:00:00Z"]
                }, {
                    "id": "BID_458_TheGoldenSkeleton",
                    "name": "Radiant Mantle",
                    "description": "The frozen rays of ancient star.",
                    "type": {
                        "value": "backpack",
                        "displayValue": "Back Bling",
                        "backendValue": "AthenaBackpack"
                    },
                    "rarity": {
                        "value": "legendary",
                        "displayValue": "Legendary",
                        "backendValue": "EFortRarity::Legendary"
                    },
                    "series": null,
                    "set": {
                        "value": "Midas' Revenge",
                        "text": "Part of the Midas' Revenge set.",
                        "backendValue": "GoldScore"
                    },
                    "introduction": {
                        "chapter": "2",
                        "season": "2",
                        "text": "Introduced in Chapter 2, Season 2.",
                        "backendValue": 12
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/bid_458_thegoldenskeleton/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/bid_458_thegoldenskeleton/icon.png",
                        "featured": null,
                        "other": null
                    },
                    "variants": [{
                        "channel": "Parts",
                        "type": "STYLE",
                        "options": [{
                            "tag": "Stage1",
                            "name": "DEFAULT",
                            "image": "https://fortnite-api.com/images/cosmetics/br/bid_458_thegoldenskeleton/variants/parts/stage1.png"
                        }, {
                            "tag": "Stage2",
                            "name": "NON GLOWING",
                            "image": "https://fortnite-api.com/images/cosmetics/br/bid_458_thegoldenskeleton/variants/parts/stage2.png"
                        }, {
                            "tag": "Stage3",
                            "name": "SKELETON KING",
                            "image": "https://fortnite-api.com/images/cosmetics/br/bid_458_thegoldenskeleton/variants/parts/stage3.png"
                        }]
                    }],
                    "gameplayTags": ["Cosmetics.UserFacingFlags.HasVariants", "Cosmetics.Source.ItemShop", "Cosmetics.Filter.Season.12", "Cosmetics.Set.GoldScore"],
                    "displayAssetPath": null,
                    "definitionPath": null,
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Backpacks/BID_458_TheGoldenSkeleton",
                    "added": "2020-01-15T09:35:49Z",
                    "shopHistory": ["2020-05-14T00:00:00Z"]
                }]
            }, {
                "regularPrice": 1500,
                "finalPrice": 1500,
                "bundle": null,
                "banner": {
                    "value": "New Style!",
                    "backendValue": "NewStyle"
                },
                "giftable": true,
                "refundable": true,
                "sortPriority": -2,
                "categories": ["Panel 1"],
                "devName": "[VIRTUAL]1 x Skellon for 1500 MtxCurrency",
                "offerId": "v2:/1ac5a6acc2c2d498c56b40befd41e5857f5e38637f75eb6eb672b34a126e2371",
                "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_Glider_ID_193_TheGoldenSkeleton",
                "items": [{
                    "id": "Glider_ID_193_TheGoldenSkeleton",
                    "name": "Skellon",
                    "description": "Nothing stops a dragon.",
                    "type": {
                        "value": "glider",
                        "displayValue": "Glider",
                        "backendValue": "AthenaGlider"
                    },
                    "rarity": {
                        "value": "legendary",
                        "displayValue": "Legendary",
                        "backendValue": "EFortRarity::Legendary"
                    },
                    "series": null,
                    "set": {
                        "value": "Midas' Revenge",
                        "text": "Part of the Midas' Revenge set.",
                        "backendValue": "GoldScore"
                    },
                    "introduction": {
                        "chapter": "2",
                        "season": "2",
                        "text": "Introduced in Chapter 2, Season 2.",
                        "backendValue": 12
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/glider_id_193_thegoldenskeleton/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/glider_id_193_thegoldenskeleton/icon.png",
                        "featured": "https://fortnite-api.com/images/cosmetics/br/glider_id_193_thegoldenskeleton/featured.png",
                        "other": null
                    },
                    "variants": [{
                        "channel": "Particle",
                        "type": "STYLE",
                        "options": [{
                            "tag": "Particle1",
                            "name": "DEFAULT",
                            "image": "https://fortnite-api.com/images/cosmetics/br/glider_id_193_thegoldenskeleton/variants/particle/particle1.png"
                        }, {
                            "tag": "Particle2",
                            "name": "NON GLOWING",
                            "image": "https://fortnite-api.com/images/cosmetics/br/glider_id_193_thegoldenskeleton/variants/particle/particle2.png"
                        }, {
                            "tag": "Particle3",
                            "name": "CHALLENGE",
                            "image": "https://fortnite-api.com/images/cosmetics/br/glider_id_193_thegoldenskeleton/variants/particle/particle3.png"
                        }]
                    }],
                    "gameplayTags": ["Cosmetics.Source.ItemShop", "Cosmetics.UserFacingFlags.HasVariants", "Cosmetics.Filter.Season.12", "Cosmetics.Set.GoldScore"],
                    "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_Glider_ID_193_TheGoldenSkeleton",
                    "definitionPath": null,
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Gliders/Glider_ID_193_TheGoldenSkeleton",
                    "added": "2020-01-15T09:35:53Z",
                    "shopHistory": ["2020-03-25T00:00:00Z", "2020-03-26T00:00:00Z", "2020-03-27T00:00:00Z", "2020-03-28T00:00:00Z", "2020-03-29T00:00:00Z", "2020-03-30T00:00:00Z", "2020-03-31T00:00:00Z", "2020-05-14T00:00:00Z"]
                }]
            }, {
                "regularPrice": 1500,
                "finalPrice": 1500,
                "bundle": null,
                "banner": null,
                "giftable": true,
                "refundable": true,
                "sortPriority": -6,
                "categories": ["Panel 2"],
                "devName": "[VIRTUAL]1 x Infinity, 1 x Starfield for 1500 MtxCurrency",
                "offerId": "v2:/6c032f7ce9f572e3195191806e8a2228f162d1f9104873346b5df481d6bbf67e",
                "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_CID_507_Athena_Commando_M_StarWalker",
                "items": [{
                    "id": "CID_507_Athena_Commando_M_StarWalker",
                    "name": "Infinity",
                    "description": "Victory is in the stars.",
                    "type": {
                        "value": "outfit",
                        "displayValue": "Outfit",
                        "backendValue": "AthenaCharacter"
                    },
                    "rarity": {
                        "value": "epic",
                        "displayValue": "Epic",
                        "backendValue": "EFortRarity::Epic"
                    },
                    "series": null,
                    "set": {
                        "value": "Star Walker",
                        "text": "Part of the Star Walker set.",
                        "backendValue": "StarWalker"
                    },
                    "introduction": {
                        "chapter": "1",
                        "season": "X",
                        "text": "Introduced in Chapter 1, Season X.",
                        "backendValue": 10
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/cid_507_athena_commando_m_starwalker/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/cid_507_athena_commando_m_starwalker/icon.png",
                        "featured": "https://fortnite-api.com/images/cosmetics/br/cid_507_athena_commando_m_starwalker/featured.png",
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.Source.ItemShop", "Cosmetics.Set.StarWalker", "Cosmetics.Filter.Season.10"],
                    "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_CID_507_Athena_Commando_M_StarWalker",
                    "definitionPath": "FortniteGame/Content/Athena/Heroes/HID_507_Athena_Commando_M_StarWalker",
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Characters/CID_507_Athena_Commando_M_StarWalker",
                    "added": "2019-11-20T12:49:52Z",
                    "shopHistory": ["2019-08-25T00:00:00Z", "2019-08-26T00:00:00Z", "2019-10-04T00:00:00Z", "2019-11-06T00:00:00Z", "2019-12-06T00:00:00Z", "2020-02-03T00:00:00Z", "2020-03-15T00:00:00Z", "2020-04-13T00:00:00Z", "2020-05-14T00:00:00Z"]
                }, {
                    "id": "BID_338_StarWalker",
                    "name": "Starfield",
                    "description": "The fate of the galaxy rests on your shoulders.",
                    "type": {
                        "value": "backpack",
                        "displayValue": "Back Bling",
                        "backendValue": "AthenaBackpack"
                    },
                    "rarity": {
                        "value": "epic",
                        "displayValue": "Epic",
                        "backendValue": "EFortRarity::Epic"
                    },
                    "series": null,
                    "set": {
                        "value": "Star Walker",
                        "text": "Part of the Star Walker set.",
                        "backendValue": "StarWalker"
                    },
                    "introduction": {
                        "chapter": "1",
                        "season": "X",
                        "text": "Introduced in Chapter 1, Season X.",
                        "backendValue": 10
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/bid_338_starwalker/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/bid_338_starwalker/icon.png",
                        "featured": null,
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.Source.ItemShop", "Cosmetics.Set.StarWalker", "Cosmetics.Filter.Season.10"],
                    "displayAssetPath": null,
                    "definitionPath": null,
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Backpacks/BID_338_StarWalker",
                    "added": "2019-11-20T12:50:32Z",
                    "shopHistory": ["2020-05-14T00:00:00Z"]
                }]
            }, {
                "regularPrice": 1200,
                "finalPrice": 1200,
                "bundle": null,
                "banner": {
                    "value": "Selectable Styles!",
                    "backendValue": "SelectableStyles"
                },
                "giftable": true,
                "refundable": true,
                "sortPriority": -11,
                "categories": ["Panel 3"],
                "devName": "[VIRTUAL]1 x Triggerfish, 1 x Coral Commandos for 1200 MtxCurrency",
                "offerId": "v2:/0ee4d21be74bb7f6e11faab204d0a87b81cfdafb8c52b6e224d77c08fed5a858",
                "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_CID_624_Athena_Commando_M_TeriyakiWarrior",
                "items": [{
                    "id": "CID_624_Athena_Commando_M_TeriyakiWarrior",
                    "name": "Triggerfish",
                    "description": "Stick it to 'em.",
                    "type": {
                        "value": "outfit",
                        "displayValue": "Outfit",
                        "backendValue": "AthenaCharacter"
                    },
                    "rarity": {
                        "value": "rare",
                        "displayValue": "Rare",
                        "backendValue": "EFortRarity::Rare"
                    },
                    "series": null,
                    "set": {
                        "value": "Fish Food",
                        "text": "Part of the Fish Food set.",
                        "backendValue": "TeriyakiFish"
                    },
                    "introduction": {
                        "chapter": "2",
                        "season": "1",
                        "text": "Introduced in Chapter 2, Season 1.",
                        "backendValue": 11
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/cid_624_athena_commando_m_teriyakiwarrior/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/cid_624_athena_commando_m_teriyakiwarrior/icon.png",
                        "featured": "https://fortnite-api.com/images/cosmetics/br/cid_624_athena_commando_m_teriyakiwarrior/featured.png",
                        "other": null
                    },
                    "variants": [{
                        "channel": "Parts",
                        "type": "STYLE",
                        "options": [{
                            "tag": "Stage1",
                            "name": "DEFAULT",
                            "image": "https://fortnite-api.com/images/cosmetics/br/cid_624_athena_commando_m_teriyakiwarrior/variants/parts/stage1.png"
                        }, {
                            "tag": "Stage2",
                            "name": "NO FACE PAINT",
                            "image": "https://fortnite-api.com/images/cosmetics/br/cid_624_athena_commando_m_teriyakiwarrior/variants/parts/stage2.png"
                        }, {
                            "tag": "Stage3",
                            "name": "HELMET",
                            "image": "https://fortnite-api.com/images/cosmetics/br/cid_624_athena_commando_m_teriyakiwarrior/variants/parts/stage3.png"
                        }]
                    }],
                    "gameplayTags": ["Cosmetics.UserFacingFlags.HasVariants", "Cosmetics.Filter.Season.11", "Cosmetics.Source.ItemShop", "Cosmetics.Set.TeriyakiFish"],
                    "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_CID_624_Athena_Commando_M_TeriyakiWarrior",
                    "definitionPath": "FortniteGame/Content/Athena/Heroes/HID_624_Athena_Commando_M_TeriyakiWarrior",
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Characters/CID_624_Athena_Commando_M_TeriyakiWarrior",
                    "added": "2019-11-23T00:00:04Z",
                    "shopHistory": ["2019-11-23T00:00:00Z", "2019-11-24T00:00:00Z", "2020-01-06T00:00:00Z", "2020-02-13T00:00:00Z", "2020-03-21T00:00:00Z", "2020-05-14T00:00:00Z"]
                }, {
                    "id": "BID_421_TeriyakiWarrior",
                    "name": "Coral Commandos",
                    "description": "Ready for the trenches. \r\nReactive: Sings songs for those you eliminate.",
                    "type": {
                        "value": "backpack",
                        "displayValue": "Back Bling",
                        "backendValue": "AthenaBackpack"
                    },
                    "rarity": {
                        "value": "rare",
                        "displayValue": "Rare",
                        "backendValue": "EFortRarity::Rare"
                    },
                    "series": null,
                    "set": {
                        "value": "Fish Food",
                        "text": "Part of the Fish Food set.",
                        "backendValue": "TeriyakiFish"
                    },
                    "introduction": {
                        "chapter": "2",
                        "season": "1",
                        "text": "Introduced in Chapter 2, Season 1.",
                        "backendValue": 11
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/bid_421_teriyakiwarrior/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/bid_421_teriyakiwarrior/icon.png",
                        "featured": null,
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.Filter.Season.11", "Cosmetics.Source.ItemShop", "Cosmetics.Set.TeriyakiFish", "Cosmetics.UserFacingFlags.Reactive"],
                    "displayAssetPath": null,
                    "definitionPath": null,
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Backpacks/BID_421_TeriyakiWarrior",
                    "added": "2019-11-23T00:00:03Z",
                    "shopHistory": ["2020-05-14T00:00:00Z"]
                }]
            }, {
                "regularPrice": 800,
                "finalPrice": 800,
                "bundle": null,
                "banner": {
                    "value": "Collect the Set!",
                    "backendValue": "CollectTheSet"
                },
                "giftable": true,
                "refundable": true,
                "sortPriority": -7,
                "categories": ["Panel 2"],
                "devName": "[VIRTUAL]1 x Star Strike for 800 MtxCurrency",
                "offerId": "v2:/cd706a6fbc8e40b77cbc9c2092dd6280fbfd8bd715e9f7134a950208ed66dc70",
                "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_Pickaxe_ID_253_StarWalker",
                "items": [{
                    "id": "Pickaxe_ID_253_StarWalker",
                    "name": "Star Strike",
                    "description": "Star powered stellar axe.",
                    "type": {
                        "value": "pickaxe",
                        "displayValue": "Harvesting Tool",
                        "backendValue": "AthenaPickaxe"
                    },
                    "rarity": {
                        "value": "rare",
                        "displayValue": "Rare",
                        "backendValue": "EFortRarity::Rare"
                    },
                    "series": null,
                    "set": {
                        "value": "Star Walker",
                        "text": "Part of the Star Walker set.",
                        "backendValue": "StarWalker"
                    },
                    "introduction": {
                        "chapter": "1",
                        "season": "X",
                        "text": "Introduced in Chapter 1, Season X.",
                        "backendValue": 10
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/pickaxe_id_253_starwalker/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/pickaxe_id_253_starwalker/icon.png",
                        "featured": "https://fortnite-api.com/images/cosmetics/br/pickaxe_id_253_starwalker/featured.png",
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.Source.ItemShop", "Cosmetics.Set.StarWalker", "Cosmetics.Filter.Season.10"],
                    "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_Pickaxe_ID_253_StarWalker",
                    "definitionPath": "FortniteGame/Content/Athena/Items/Weapons/WID_Harvest_Pickaxe_StarWalker",
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Pickaxes/Pickaxe_ID_253_StarWalker",
                    "added": "2019-11-20T12:50:46Z",
                    "shopHistory": ["2019-08-25T00:00:00Z", "2019-08-26T00:00:00Z", "2019-10-04T00:00:00Z", "2019-11-06T00:00:00Z", "2019-12-06T00:00:00Z", "2020-02-03T00:00:00Z", "2020-03-15T00:00:00Z", "2020-04-13T00:00:00Z", "2020-05-14T00:00:00Z"]
                }]
            }, {
                "regularPrice": 500,
                "finalPrice": 500,
                "bundle": null,
                "banner": {
                    "value": "Animated!",
                    "backendValue": "Animated"
                },
                "giftable": true,
                "refundable": true,
                "sortPriority": -12,
                "categories": ["Panel 3"],
                "devName": "[VIRTUAL]1 x Bubbleflage for 500 MtxCurrency",
                "offerId": "v2:/7eb4c1e3c2f55320ba190444772939c9f5857a75beac2760e546dd4359a3ddbd",
                "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_Wrap_176_TeriyakiWarrior",
                "items": [{
                    "id": "Wrap_176_TeriyakiWarrior",
                    "name": "Bubbleflage",
                    "description": "Show your style.",
                    "type": {
                        "value": "wrap",
                        "displayValue": "Wrap",
                        "backendValue": "AthenaItemWrap"
                    },
                    "rarity": {
                        "value": "rare",
                        "displayValue": "Rare",
                        "backendValue": "EFortRarity::Rare"
                    },
                    "series": null,
                    "set": {
                        "value": "Fish Food",
                        "text": "Part of the Fish Food set.",
                        "backendValue": "TeriyakiFish"
                    },
                    "introduction": {
                        "chapter": "2",
                        "season": "1",
                        "text": "Introduced in Chapter 2, Season 1.",
                        "backendValue": 11
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/wrap_176_teriyakiwarrior/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/wrap_176_teriyakiwarrior/icon.png",
                        "featured": "https://fortnite-api.com/images/cosmetics/br/wrap_176_teriyakiwarrior/featured.png",
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.Filter.Season.11", "Cosmetics.Source.ItemShop", "Cosmetics.Set.TeriyakiFish", "Cosmetics.UserFacingFlags.Wrap.Animated"],
                    "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_Wrap_176_TeriyakiWarrior",
                    "definitionPath": null,
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/ItemWraps/Wrap_176_TeriyakiWarrior",
                    "added": "2019-11-23T00:00:04Z",
                    "shopHistory": ["2019-11-23T00:00:00Z", "2019-11-24T00:00:00Z", "2020-01-06T00:00:00Z", "2020-02-13T00:00:00Z", "2020-03-21T00:00:00Z", "2020-05-14T00:00:00Z"]
                }]
            }, {
                "regularPrice": 500,
                "finalPrice": 500,
                "bundle": null,
                "banner": {
                    "value": "Animated!",
                    "backendValue": "Animated"
                },
                "giftable": true,
                "refundable": true,
                "sortPriority": -8,
                "categories": ["Panel 2"],
                "devName": "[VIRTUAL]1 x Eternal Zero for 500 MtxCurrency",
                "offerId": "v2:/a51c4ed8755bc09c4cc1796a944ab8d5b21f38e18f48b1f772307e502ae2cc58",
                "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_Wrap_111_ZeroPointCeiling",
                "items": [{
                    "id": "Wrap_111_ZeroPointCeiling",
                    "name": "Eternal Zero",
                    "description": "Show your style.",
                    "type": {
                        "value": "wrap",
                        "displayValue": "Wrap",
                        "backendValue": "AthenaItemWrap"
                    },
                    "rarity": {
                        "value": "rare",
                        "displayValue": "Rare",
                        "backendValue": "EFortRarity::Rare"
                    },
                    "series": null,
                    "set": {
                        "value": "Zero Point",
                        "text": "Part of the Zero Point set.",
                        "backendValue": "ZeroPoint"
                    },
                    "introduction": {
                        "chapter": "1",
                        "season": "X",
                        "text": "Introduced in Chapter 1, Season X.",
                        "backendValue": 10
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/wrap_111_zeropointceiling/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/wrap_111_zeropointceiling/icon.png",
                        "featured": "https://fortnite-api.com/images/cosmetics/br/wrap_111_zeropointceiling/featured.png",
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.Set.ZeroPoint", "Cosmetics.Source.ItemShop", "Cosmetics.UserFacingFlags.Wrap.Animated", "Cosmetics.Filter.Season.10"],
                    "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_Wrap_111_ZeroPointCeiling",
                    "definitionPath": null,
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/ItemWraps/Wrap_111_ZeroPointCeiling",
                    "added": "2019-11-20T12:48:23Z",
                    "shopHistory": ["2019-08-25T00:00:00Z", "2019-08-26T00:00:00Z", "2019-09-17T00:00:00Z", "2019-10-04T00:00:00Z", "2019-11-06T00:00:00Z", "2019-12-06T00:00:00Z", "2020-02-03T00:00:00Z", "2020-03-15T00:00:00Z", "2020-04-13T00:00:00Z", "2020-05-14T00:00:00Z"]
                }]
            }]
        },
        "daily": {
            "name": "Daily",
            "entries": [{
                "regularPrice": 1200,
                "finalPrice": 1200,
                "bundle": null,
                "banner": {
                    "value": "Selectable Styles!",
                    "backendValue": "SelectableStyles"
                },
                "giftable": true,
                "refundable": true,
                "sortPriority": 0,
                "categories": ["Daily 1"],
                "devName": "[VIRTUAL]1 x Maki Master, 1 x Shrimpy for 1200 MtxCurrency",
                "offerId": "v2:/88578e6383362d6f342579edd244688085b1976373c25a98d6a3ac35cb3ff8c8",
                "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_CID_271_Athena_Commando_F_SushiChef",
                "items": [{
                    "id": "CID_271_Athena_Commando_F_SushiChef",
                    "name": "Maki Master",
                    "description": "Roll up your sleeves and get to work.",
                    "type": {
                        "value": "outfit",
                        "displayValue": "Outfit",
                        "backendValue": "AthenaCharacter"
                    },
                    "rarity": {
                        "value": "rare",
                        "displayValue": "Rare",
                        "backendValue": "EFortRarity::Rare"
                    },
                    "series": null,
                    "set": {
                        "value": "Sushi",
                        "text": "Part of the Sushi set.",
                        "backendValue": "Sushi"
                    },
                    "introduction": {
                        "chapter": "1",
                        "season": "6",
                        "text": "Introduced in Chapter 1, Season 6.",
                        "backendValue": 6
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/cid_271_athena_commando_f_sushichef/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/cid_271_athena_commando_f_sushichef/icon.png",
                        "featured": "https://fortnite-api.com/images/cosmetics/br/cid_271_athena_commando_f_sushichef/featured.png",
                        "other": null
                    },
                    "variants": [{
                        "channel": "Material",
                        "type": "STYLE",
                        "options": [{
                            "tag": "Mat1",
                            "name": "DEFAULT",
                            "image": "https://fortnite-api.com/images/cosmetics/br/cid_271_athena_commando_f_sushichef/variants/material/mat1.png"
                        }, {
                            "tag": "Mat2",
                            "name": "NIGHT",
                            "image": "https://fortnite-api.com/images/cosmetics/br/cid_271_athena_commando_f_sushichef/variants/material/mat2.png"
                        }]
                    }],
                    "gameplayTags": ["Cosmetics.Source.ItemShop", "Cosmetics.Set.Sushi", "Cosmetics.UserFacingFlags.HasVariants", "Cosmetics.Filter.Season.6"],
                    "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_CID_271_Athena_Commando_F_SushiChef",
                    "definitionPath": "FortniteGame/Content/Athena/Heroes/HID_271_Athena_Commando_F_SushiChef",
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Characters/CID_271_Athena_Commando_F_SushiChef",
                    "added": "2019-11-20T12:50:12Z",
                    "shopHistory": ["2018-11-21T00:00:00Z", "2018-12-22T00:00:00Z", "2019-01-10T00:00:00Z", "2019-02-11T00:00:00Z", "2019-04-01T00:00:00Z", "2019-04-19T00:00:00Z", "2019-05-02T00:00:00Z", "2019-05-29T00:00:00Z", "2019-06-14T00:00:00Z", "2019-12-09T00:00:00Z", "2020-01-30T00:00:00Z", "2020-02-19T00:00:00Z", "2020-04-14T00:00:00Z", "2020-05-14T00:00:00Z"]
                }, {
                    "id": "BID_151_SushiChefFemale",
                    "name": "Shrimpy",
                    "description": "Pack a tasty snack on your back.",
                    "type": {
                        "value": "backpack",
                        "displayValue": "Back Bling",
                        "backendValue": "AthenaBackpack"
                    },
                    "rarity": {
                        "value": "rare",
                        "displayValue": "Rare",
                        "backendValue": "EFortRarity::Rare"
                    },
                    "series": null,
                    "set": {
                        "value": "Sushi",
                        "text": "Part of the Sushi set.",
                        "backendValue": "Sushi"
                    },
                    "introduction": {
                        "chapter": "1",
                        "season": "6",
                        "text": "Introduced in Chapter 1, Season 6.",
                        "backendValue": 6
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/bid_151_sushicheffemale/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/bid_151_sushicheffemale/icon.png",
                        "featured": null,
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.Source.ItemShop", "Cosmetics.Set.Sushi", "Cosmetics.Filter.Season.6"],
                    "displayAssetPath": null,
                    "definitionPath": null,
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Backpacks/BID_151_SushiChefFemale",
                    "added": "2019-11-20T12:48:04Z",
                    "shopHistory": ["2020-05-14T00:00:00Z"]
                }]
            }, {
                "regularPrice": 1200,
                "finalPrice": 1200,
                "bundle": null,
                "banner": null,
                "giftable": true,
                "refundable": true,
                "sortPriority": 0,
                "categories": ["Daily 2"],
                "devName": "[VIRTUAL]1 x Sparkplug, 1 x Scrappy for 1200 MtxCurrency",
                "offerId": "v2:/a2200c0620df718dfa73b151b343af8fa98d775fcf2b3c33d40e3ffcc4cb1dbc",
                "displayAssetPath": null,
                "items": [{
                    "id": "CID_335_Athena_Commando_F_Scrapyard",
                    "name": "Sparkplug",
                    "description": "Scrap the competition.",
                    "type": {
                        "value": "outfit",
                        "displayValue": "Outfit",
                        "backendValue": "AthenaCharacter"
                    },
                    "rarity": {
                        "value": "rare",
                        "displayValue": "Rare",
                        "backendValue": "EFortRarity::Rare"
                    },
                    "series": null,
                    "set": {
                        "value": "Boneyard",
                        "text": "Part of the Boneyard set.",
                        "backendValue": "Scrapyard"
                    },
                    "introduction": {
                        "chapter": "1",
                        "season": "7",
                        "text": "Introduced in Chapter 1, Season 7.",
                        "backendValue": 7
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/cid_335_athena_commando_f_scrapyard/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/cid_335_athena_commando_f_scrapyard/icon.png",
                        "featured": "https://fortnite-api.com/images/cosmetics/br/cid_335_athena_commando_f_scrapyard/featured.png",
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.Source.ItemShop", "Cosmetics.Set.Scrapyard", "Cosmetics.Filter.Season.7"],
                    "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_CID_335_Athena_Commando_F_Scrapyard",
                    "definitionPath": "FortniteGame/Content/Athena/Heroes/HID_335_Athena_Commando_F_Scrapyard",
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Characters/CID_335_Athena_Commando_F_Scrapyard",
                    "added": "2019-11-20T12:48:08Z",
                    "shopHistory": ["2019-02-10T00:00:00Z", "2019-02-11T00:00:00Z", "2019-05-02T00:00:00Z", "2019-06-03T00:00:00Z", "2019-07-17T00:00:00Z", "2019-08-04T00:00:00Z", "2019-09-03T00:00:00Z", "2019-09-19T00:00:00Z", "2019-10-08T00:00:00Z", "2019-11-04T00:00:00Z", "2019-12-03T00:00:00Z", "2020-01-02T00:00:00Z", "2020-02-05T00:00:00Z", "2020-03-26T00:00:00Z", "2020-04-11T00:00:00Z", "2020-05-14T00:00:00Z"]
                }, {
                    "id": "BID_206_ScrapyardFemale",
                    "name": "Scrappy",
                    "description": "Barking out of the Boneyard.",
                    "type": {
                        "value": "backpack",
                        "displayValue": "Back Bling",
                        "backendValue": "AthenaBackpack"
                    },
                    "rarity": {
                        "value": "rare",
                        "displayValue": "Rare",
                        "backendValue": "EFortRarity::Rare"
                    },
                    "series": null,
                    "set": {
                        "value": "Boneyard",
                        "text": "Part of the Boneyard set.",
                        "backendValue": "Scrapyard"
                    },
                    "introduction": {
                        "chapter": "1",
                        "season": "7",
                        "text": "Introduced in Chapter 1, Season 7.",
                        "backendValue": 7
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/bid_206_scrapyardfemale/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/bid_206_scrapyardfemale/icon.png",
                        "featured": null,
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.Source.ItemShop", "Cosmetics.Set.Scrapyard", "Cosmetics.Filter.Season.7"],
                    "displayAssetPath": null,
                    "definitionPath": null,
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Backpacks/BID_206_ScrapyardFemale",
                    "added": "2019-11-20T12:50:36Z",
                    "shopHistory": ["2020-05-14T00:00:00Z"]
                }]
            }, {
                "regularPrice": 500,
                "finalPrice": 500,
                "bundle": null,
                "banner": null,
                "giftable": true,
                "refundable": true,
                "sortPriority": 0,
                "categories": ["Daily 4"],
                "devName": "[VIRTUAL]1 x Crabby for 500 MtxCurrency",
                "offerId": "v2:/a0fa7aa3b7107743b599d541709939eb63575376f9f76193e01e3a8730d55a94",
                "displayAssetPath": null,
                "items": [{
                    "id": "EID_CrabDance",
                    "name": "Crabby",
                    "description": "Ready in a pinch.",
                    "type": {
                        "value": "emote",
                        "displayValue": "Emote",
                        "backendValue": "AthenaDance"
                    },
                    "rarity": {
                        "value": "rare",
                        "displayValue": "Rare",
                        "backendValue": "EFortRarity::Rare"
                    },
                    "series": null,
                    "set": null,
                    "introduction": {
                        "chapter": "1",
                        "season": "9",
                        "text": "Introduced in Chapter 1, Season 9.",
                        "backendValue": 9
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/eid_crabdance/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/eid_crabdance/icon.png",
                        "featured": null,
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.EmoteType.Dance", "Cosmetics.Source.ItemShop", "Cosmetics.Filter.Season.9"],
                    "displayAssetPath": null,
                    "definitionPath": null,
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Dances/EID_CrabDance",
                    "added": "2019-11-20T12:49:45Z",
                    "shopHistory": ["2019-07-02T00:00:00Z", "2019-07-17T00:00:00Z", "2019-07-26T00:00:00Z", "2019-08-15T00:00:00Z", "2019-09-20T00:00:00Z", "2019-11-03T00:00:00Z", "2019-11-23T00:00:00Z", "2019-12-20T00:00:00Z", "2020-01-27T00:00:00Z", "2020-02-17T00:00:00Z", "2020-03-17T00:00:00Z", "2020-04-10T00:00:00Z", "2020-05-14T00:00:00Z"]
                }]
            }, {
                "regularPrice": 500,
                "finalPrice": 500,
                "bundle": null,
                "banner": null,
                "giftable": true,
                "refundable": true,
                "sortPriority": 0,
                "categories": ["Daily 5"],
                "devName": "[VIRTUAL]1 x Hand Signals for 500 MtxCurrency",
                "offerId": "v2:/2d8ac39d4a96ae4c015e4073a0e9c12bed1ebf1eb6a768623d8488a622ecda44",
                "displayAssetPath": null,
                "items": [{
                    "id": "EID_HandSignals",
                    "name": "Hand Signals",
                    "description": "All signals go?",
                    "type": {
                        "value": "emote",
                        "displayValue": "Emote",
                        "backendValue": "AthenaDance"
                    },
                    "rarity": {
                        "value": "rare",
                        "displayValue": "Rare",
                        "backendValue": "EFortRarity::Rare"
                    },
                    "series": null,
                    "set": null,
                    "introduction": {
                        "chapter": "1",
                        "season": "5",
                        "text": "Introduced in Chapter 1, Season 5.",
                        "backendValue": 5
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/eid_handsignals/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/eid_handsignals/icon.png",
                        "featured": null,
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.EmoteType.Dance", "Cosmetics.Source.ItemShop", "Cosmetics.Filter.Season.5"],
                    "displayAssetPath": null,
                    "definitionPath": null,
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Dances/EID_HandSignals",
                    "added": "2019-11-20T12:48:10Z",
                    "shopHistory": ["2018-08-18T00:00:00Z", "2018-09-11T00:00:00Z", "2018-10-16T00:00:00Z", "2018-11-19T00:00:00Z", "2018-12-24T00:00:00Z", "2019-01-19T00:00:00Z", "2019-03-10T00:00:00Z", "2019-07-03T00:00:00Z", "2020-01-02T00:00:00Z", "2020-02-17T00:00:00Z", "2020-03-13T00:00:00Z", "2020-04-09T00:00:00Z", "2020-05-14T00:00:00Z"]
                }]
            }, {
                "regularPrice": 500,
                "finalPrice": 500,
                "bundle": null,
                "banner": null,
                "giftable": true,
                "refundable": true,
                "sortPriority": 0,
                "categories": ["Daily 3"],
                "devName": "[VIRTUAL]1 x Laugh It Up for 500 MtxCurrency",
                "offerId": "v2:/fceb42a6183222eb921800a15d92e3b51f76afabbcb1648e07054873d0689a3a",
                "displayAssetPath": null,
                "items": [{
                    "id": "EID_Laugh",
                    "name": "Laugh It Up",
                    "description": "What's so funny?",
                    "type": {
                        "value": "emote",
                        "displayValue": "Emote",
                        "backendValue": "AthenaDance"
                    },
                    "rarity": {
                        "value": "rare",
                        "displayValue": "Rare",
                        "backendValue": "EFortRarity::Rare"
                    },
                    "series": null,
                    "set": null,
                    "introduction": {
                        "chapter": "1",
                        "season": "4",
                        "text": "Introduced in Chapter 1, Season 4.",
                        "backendValue": 4
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/eid_laugh/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/eid_laugh/icon.png",
                        "featured": null,
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.EmoteType.Dance", "Cosmetics.Source.ItemShop", "Phoebe.Cosmetic.Minus.Zone2", "Phoebe.Cosmetic.Minus.Zone1", "Cosmetics.Filter.Season.4"],
                    "displayAssetPath": null,
                    "definitionPath": null,
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Dances/EID_Laugh",
                    "added": "2019-11-20T12:49:43Z",
                    "shopHistory": ["2018-06-04T00:00:00Z", "2018-07-26T00:00:00Z", "2018-09-05T00:00:00Z", "2018-10-09T00:00:00Z", "2018-12-11T00:00:00Z", "2018-12-21T00:00:00Z", "2019-01-24T00:00:00Z", "2019-03-11T00:00:00Z", "2019-04-17T00:00:00Z", "2019-05-10T00:00:00Z", "2019-06-09T00:00:00Z", "2019-07-15T00:00:00Z", "2019-08-07T00:00:00Z", "2019-08-18T00:00:00Z", "2019-09-10T00:00:00Z", "2019-09-11T00:00:00Z", "2019-10-09T00:00:00Z", "2020-01-07T00:00:00Z", "2020-01-29T00:00:00Z", "2020-02-22T00:00:00Z", "2020-03-19T00:00:00Z", "2020-04-13T00:00:00Z", "2020-05-14T00:00:00Z"]
                }]
            }, {
                "regularPrice": 200,
                "finalPrice": 200,
                "bundle": null,
                "banner": null,
                "giftable": true,
                "refundable": true,
                "sortPriority": 0,
                "categories": ["Daily 6"],
                "devName": "[VIRTUAL]1 x Howl for 200 MtxCurrency",
                "offerId": "v2:/7354df1ffb1dd982904129ff74ccdf8b833850c4baa14b32cc05b33664302bfd",
                "displayAssetPath": null,
                "items": [{
                    "id": "EID_WolfHowl",
                    "name": "Howl",
                    "description": "Stand in front of a moon for maximum effect.",
                    "type": {
                        "value": "emote",
                        "displayValue": "Emote",
                        "backendValue": "AthenaDance"
                    },
                    "rarity": {
                        "value": "uncommon",
                        "displayValue": "Uncommon",
                        "backendValue": "EFortRarity::Uncommon"
                    },
                    "series": null,
                    "set": null,
                    "introduction": {
                        "chapter": "1",
                        "season": "6",
                        "text": "Introduced in Chapter 1, Season 6.",
                        "backendValue": 6
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/eid_wolfhowl/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/eid_wolfhowl/icon.png",
                        "featured": null,
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.EmoteType.Dance", "Cosmetics.Source.ItemShop", "Cosmetics.Filter.Season.6"],
                    "displayAssetPath": null,
                    "definitionPath": null,
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Dances/EID_WolfHowl",
                    "added": "2019-11-20T12:49:41Z",
                    "shopHistory": ["2018-10-29T00:00:00Z", "2018-11-01T00:00:00Z", "2018-11-28T00:00:00Z", "2018-12-29T00:00:00Z", "2019-07-29T00:00:00Z", "2019-08-25T00:00:00Z", "2019-10-31T00:00:00Z", "2019-12-08T00:00:00Z", "2020-01-05T00:00:00Z", "2020-04-05T00:00:00Z", "2020-05-14T00:00:00Z"]
                }]
            }]
        },
        "votes": null,
        "voteWinners": null
    }
}
```