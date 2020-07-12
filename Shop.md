# Example Methods <br> └ **Fortnite.BRShop(lang)**
* lang [String] - Language -> `"en"`


***

```JavaScript
Fortnite.BRShop("en")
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
        "hash": "5dbe726bc0895fb1ce7159cbbd40fe946f3541f9",
        "date": "2020-07-12T00:00:00Z",
        "featured": {
            "name": "Featured",
            "entries": [{
                "regularPrice": 2000,
                "finalPrice": 2000,
                "bundle": null,
                "banner": {
                    "value": "Selectable Styles!",
                    "backendValue": "SelectableStyles"
                },
                "giftable": true,
                "refundable": true,
                "sortPriority": -11,
                "categories": ["Panel 3"],
                "devName": "[VIRTUAL]1 x Power Chord, 1 x Six String for 2000 MtxCurrency",
                "offerId": "v2:/22ff277520f96c38148640e408bdee3ebd34c1d3fe3151a8c7faf751f9fae253",
                "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_CID_097_Athena_Commando_F_RockerPunk",
                "items": [{
                    "id": "CID_097_Athena_Commando_F_RockerPunk",
                    "name": "Power Chord",
                    "description": "Bring on the noise complaints.",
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
                        "value": "Volume 11",
                        "text": "Part of the Volume 11 set.",
                        "backendValue": "Volume11"
                    },
                    "introduction": {
                        "chapter": "1",
                        "season": "3",
                        "text": "Introduced in Chapter 1, Season 3.",
                        "backendValue": 3
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/cid_097_athena_commando_f_rockerpunk/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/cid_097_athena_commando_f_rockerpunk/icon.png",
                        "featured": "https://fortnite-api.com/images/cosmetics/br/cid_097_athena_commando_f_rockerpunk/featured.png",
                        "other": null
                    },
                    "variants": [{
                        "channel": "Material",
                        "type": "COLOR",
                        "options": [{
                            "tag": "Mat1",
                            "name": "DEFAULT",
                            "image": "https://fortnite-api.com/images/cosmetics/br/cid_097_athena_commando_f_rockerpunk/variants/material/mat1.png"
                        }, {
                            "tag": "Mat2",
                            "name": "ROGUE",
                            "image": "https://fortnite-api.com/images/cosmetics/br/cid_097_athena_commando_f_rockerpunk/variants/material/mat2.png"
                        }]
                    }],
                    "gameplayTags": ["Cosmetics.Source.ItemShop", "Cosmetics.Set.Volume11", "Cosmetics.Filter.Season.3", "Cosmetics.UserFacingFlags.HasVariants"],
                    "showcaseVideo": "pIqtsZLLdnc",
                    "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_CID_097_Athena_Commando_F_RockerPunk",
                    "definitionPath": "FortniteGame/Content/Athena/Heroes/HID_097_Athena_Commando_F_RockerPunk",
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Characters/CID_097_Athena_Commando_F_RockerPunk",
                    "added": "2019-11-20T12:50:26Z",
                    "shopHistory": ["2018-03-25T00:00:00Z", "2018-03-26T00:00:00Z", "2018-03-27T00:00:00Z", "2018-09-10T00:00:00Z", "2018-10-23T00:00:00Z", "2018-12-13T00:00:00Z", "2019-01-31T00:00:00Z", "2019-03-19T00:00:00Z", "2019-04-16T00:00:00Z", "2019-05-11T00:00:00Z", "2019-06-10T00:00:00Z", "2019-08-08T00:00:00Z", "2019-12-06T00:00:00Z", "2020-02-05T00:00:00Z", "2020-03-13T00:00:00Z", "2020-05-04T00:00:00Z", "2020-06-08T00:00:00Z", "2020-07-12T00:00:00Z"]
                }, {
                    "id": "BID_034_RockerPunk",
                    "name": "Six String",
                    "description": "Tuned for mayhem.",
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
                        "value": "Volume 11",
                        "text": "Part of the Volume 11 set.",
                        "backendValue": "Volume11"
                    },
                    "introduction": {
                        "chapter": "1",
                        "season": "3",
                        "text": "Introduced in Chapter 1, Season 3.",
                        "backendValue": 3
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/bid_034_rockerpunk/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/bid_034_rockerpunk/icon.png",
                        "featured": null,
                        "other": null
                    },
                    "variants": [{
                        "channel": "Material",
                        "type": "COLOR",
                        "options": [{
                            "tag": "Mat1",
                            "name": "DEFAULT",
                            "image": "https://fortnite-api.com/images/cosmetics/br/bid_034_rockerpunk/variants/material/mat1.png"
                        }, {
                            "tag": "Mat2",
                            "name": "ROGUE",
                            "image": "https://fortnite-api.com/images/cosmetics/br/bid_034_rockerpunk/variants/material/mat2.png"
                        }]
                    }],
                    "gameplayTags": ["Cosmetics.Source.ItemShop", "Cosmetics.Set.Volume11", "Cosmetics.Filter.Season.3", "Cosmetics.UserFacingFlags.HasVariants"],
                    "showcaseVideo": "XJsxs83kLcc",
                    "displayAssetPath": null,
                    "definitionPath": null,
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Backpacks/BID_034_RockerPunk",
                    "added": "2019-11-20T12:50:41Z",
                    "shopHistory": ["2020-05-04T00:00:00Z", "2020-06-08T00:00:00Z", "2020-07-12T00:00:00Z"]
                }]
            }, {
                "regularPrice": 1500,
                "finalPrice": 1500,
                "bundle": null,
                "banner": {
                    "value": "Selectable Styles!",
                    "backendValue": "SelectableStyles"
                },
                "giftable": true,
                "refundable": true,
                "sortPriority": -1,
                "categories": ["Panel 1"],
                "devName": "[VIRTUAL]1 x Summer Drift, 1 x Oozie for 1500 MtxCurrency",
                "offerId": "v2:/d6e7937611cf6255f502f508ae588f319950ec4ca43599a0051620b3e086abb4",
                "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_CID_461_Athena_Commando_M_DriftSummer",
                "items": [{
                    "id": "CID_461_Athena_Commando_M_DriftSummer",
                    "name": "Summer Drift",
                    "description": "Drifting through the sunshine.",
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
                        "value": "Drift",
                        "text": "Part of the Drift set.",
                        "backendValue": "Drift"
                    },
                    "introduction": {
                        "chapter": "1",
                        "season": "9",
                        "text": "Introduced in Chapter 1, Season 9.",
                        "backendValue": 9
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/cid_461_athena_commando_m_driftsummer/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/cid_461_athena_commando_m_driftsummer/icon.png",
                        "featured": "https://fortnite-api.com/images/cosmetics/br/cid_461_athena_commando_m_driftsummer/featured.png",
                        "other": null
                    },
                    "variants": [{
                        "channel": "Parts",
                        "type": "STYLE",
                        "options": [{
                            "tag": "Stage1",
                            "name": "DEFAULT",
                            "image": "https://fortnite-api.com/images/cosmetics/br/cid_461_athena_commando_m_driftsummer/variants/parts/stage1.png"
                        }, {
                            "tag": "Stage2",
                            "name": "SHIRT",
                            "image": "https://fortnite-api.com/images/cosmetics/br/cid_461_athena_commando_m_driftsummer/variants/parts/stage2.png"
                        }]
                    }],
                    "gameplayTags": ["Cosmetics.UserFacingFlags.HasVariants", "Cosmetics.Source.ItemShop", "Cosmetics.Set.Drift", "Cosmetics.Filter.Season.9"],
                    "showcaseVideo": "DFFxu2KJX-g",
                    "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_CID_461_Athena_Commando_M_DriftSummer",
                    "definitionPath": "FortniteGame/Content/Athena/Heroes/HID_461_Athena_Commando_M_DriftSummer",
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Characters/CID_461_Athena_Commando_M_DriftSummer",
                    "added": "2019-11-20T12:49:55Z",
                    "shopHistory": ["2019-06-25T00:00:00Z", "2019-06-26T00:00:00Z", "2019-07-13T00:00:00Z", "2019-08-19T00:00:00Z", "2019-09-21T00:00:00Z", "2020-07-12T00:00:00Z"]
                }, {
                    "id": "BID_300_DriftSummer",
                    "name": "Oozie",
                    "description": "Stay hydrated.",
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
                        "value": "Drift",
                        "text": "Part of the Drift set.",
                        "backendValue": "Drift"
                    },
                    "introduction": {
                        "chapter": "1",
                        "season": "9",
                        "text": "Introduced in Chapter 1, Season 9.",
                        "backendValue": 9
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/bid_300_driftsummer/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/bid_300_driftsummer/icon.png",
                        "featured": null,
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.Set.Drift", "Cosmetics.Source.ItemShop", "Cosmetics.Filter.Season.9"],
                    "showcaseVideo": null,
                    "displayAssetPath": null,
                    "definitionPath": null,
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Backpacks/BID_300_DriftSummer",
                    "added": "2019-11-20T12:50:33Z",
                    "shopHistory": ["2020-07-12T00:00:00Z"]
                }]
            }, {
                "regularPrice": 1200,
                "finalPrice": 1200,
                "bundle": null,
                "banner": {
                    "value": "Collect the Set!",
                    "backendValue": "CollectTheSet"
                },
                "giftable": true,
                "refundable": true,
                "sortPriority": -2,
                "categories": ["Panel 1"],
                "devName": "[VIRTUAL]1 x Dual Edge for 1200 MtxCurrency",
                "offerId": "v2:/c70ca66f5ea3d1498e97a8e19fdbd09712093743bdfb365bd21191f3bd141d16",
                "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_Pickaxe_ID_230_Drift1H",
                "items": [{
                    "id": "Pickaxe_ID_230_Drift1H",
                    "name": "Dual Edge",
                    "description": "Slicing through the dimensional planes.",
                    "type": {
                        "value": "pickaxe",
                        "displayValue": "Harvesting Tool",
                        "backendValue": "AthenaPickaxe"
                    },
                    "rarity": {
                        "value": "epic",
                        "displayValue": "Epic",
                        "backendValue": "EFortRarity::Epic"
                    },
                    "series": null,
                    "set": {
                        "value": "Drift",
                        "text": "Part of the Drift set.",
                        "backendValue": "Drift"
                    },
                    "introduction": {
                        "chapter": "1",
                        "season": "9",
                        "text": "Introduced in Chapter 1, Season 9.",
                        "backendValue": 9
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/pickaxe_id_230_drift1h/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/pickaxe_id_230_drift1h/icon.png",
                        "featured": "https://fortnite-api.com/images/cosmetics/br/pickaxe_id_230_drift1h/featured.png",
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.Pickaxe.DualWield", "Cosmetics.Source.ItemShop", "Cosmetics.Set.Drift", "Cosmetics.Filter.Season.9"],
                    "showcaseVideo": "4v7kGJevoJc",
                    "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_Pickaxe_ID_230_Drift1H",
                    "definitionPath": "FortniteGame/Content/Athena/Items/Weapons/WID_Harvest_Pickaxe_Drift1H",
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Pickaxes/Pickaxe_ID_230_Drift1H",
                    "added": "2019-11-20T12:50:46Z",
                    "shopHistory": ["2019-06-25T00:00:00Z", "2019-06-26T00:00:00Z", "2019-07-13T00:00:00Z", "2019-08-19T00:00:00Z", "2019-09-21T00:00:00Z", "2020-07-12T00:00:00Z"]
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
                "sortPriority": -6,
                "categories": ["Panel 2"],
                "devName": "[VIRTUAL]1 x Zina, 1 x Tropical Stash for 1200 MtxCurrency",
                "offerId": "v2:/1cd029a99719b08398094ef74170e671480c517c30a1ba055e44436ff641ae03",
                "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_CID_721_Athena_Commando_F_PineappleBandit",
                "items": [{
                    "id": "CID_721_Athena_Commando_F_PineappleBandit",
                    "name": "Zina",
                    "description": "The pineapple bandit strikes again!",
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
                        "value": "Pineapple Bandit",
                        "text": "Part of the Pineapple Bandit set.",
                        "backendValue": "AppleThief"
                    },
                    "introduction": {
                        "chapter": "2",
                        "season": "2",
                        "text": "Introduced in Chapter 2, Season 2.",
                        "backendValue": 12
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/cid_721_athena_commando_f_pineapplebandit/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/cid_721_athena_commando_f_pineapplebandit/icon.png",
                        "featured": "https://fortnite-api.com/images/cosmetics/br/cid_721_athena_commando_f_pineapplebandit/featured.png",
                        "other": null
                    },
                    "variants": [{
                        "channel": "Parts",
                        "type": "STYLE",
                        "options": [{
                            "tag": "Stage1",
                            "name": "DEFAULT",
                            "image": "https://fortnite-api.com/images/cosmetics/br/cid_721_athena_commando_f_pineapplebandit/variants/parts/stage1.png"
                        }, {
                            "tag": "Stage2",
                            "name": "JACKET",
                            "image": "https://fortnite-api.com/images/cosmetics/br/cid_721_athena_commando_f_pineapplebandit/variants/parts/stage2.png"
                        }]
                    }],
                    "gameplayTags": ["Cosmetics.UserFacingFlags.HasVariants", "Cosmetics.Filter.Season.12", "Cosmetics.Source.ItemShop", "Cosmetics.Set.AppleThief"],
                    "showcaseVideo": "QDXYShohwno",
                    "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_CID_721_Athena_Commando_F_PineappleBandit",
                    "definitionPath": "FortniteGame/Content/Athena/Heroes/HID_721_Athena_Commando_F_PineappleBandit",
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Characters/CID_721_Athena_Commando_F_PineappleBandit",
                    "added": "2020-03-03T09:32:28Z",
                    "shopHistory": ["2020-03-08T00:00:00Z", "2020-04-08T00:00:00Z", "2020-07-12T00:00:00Z"]
                }, {
                    "id": "BID_495_PineappleBandit",
                    "name": "Tropical Stash",
                    "description": "A splash of tropical cash.",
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
                        "value": "Pineapple Bandit",
                        "text": "Part of the Pineapple Bandit set.",
                        "backendValue": "AppleThief"
                    },
                    "introduction": {
                        "chapter": "2",
                        "season": "2",
                        "text": "Introduced in Chapter 2, Season 2.",
                        "backendValue": 12
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/bid_495_pineapplebandit/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/bid_495_pineapplebandit/icon.png",
                        "featured": null,
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.Source.ItemShop", "Cosmetics.Filter.Season.12", "Cosmetics.Set.AppleThief"],
                    "showcaseVideo": null,
                    "displayAssetPath": null,
                    "definitionPath": null,
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Backpacks/BID_495_PineappleBandit",
                    "added": "2020-03-03T09:32:28Z",
                    "shopHistory": ["2020-07-12T00:00:00Z"]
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
                "sortPriority": -12,
                "categories": ["Panel 3"],
                "devName": "[VIRTUAL]1 x Anarchy Axe for 800 MtxCurrency",
                "offerId": "v2:/6caaaf37141270377434b5ff7557c16849d7a89fd8fcbd7e786ff54dc66826eb",
                "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_Pickaxe_ID_034_RockerPunk",
                "items": [{
                    "id": "Pickaxe_ID_034_RockerPunk",
                    "name": "Anarchy Axe",
                    "description": "This axe does whatever it wants.",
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
                        "value": "Volume 11",
                        "text": "Part of the Volume 11 set.",
                        "backendValue": "Volume11"
                    },
                    "introduction": {
                        "chapter": "1",
                        "season": "3",
                        "text": "Introduced in Chapter 1, Season 3.",
                        "backendValue": 3
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/pickaxe_id_034_rockerpunk/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/pickaxe_id_034_rockerpunk/icon.png",
                        "featured": "https://fortnite-api.com/images/cosmetics/br/pickaxe_id_034_rockerpunk/featured.png",
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.Source.ItemShop", "Cosmetics.Set.Volume11", "Cosmetics.Filter.Season.3"],
                    "showcaseVideo": "CzQjQRlwDRk",
                    "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_Pickaxe_ID_034_RockerPunk",
                    "definitionPath": "FortniteGame/Content/Athena/Items/Weapons/WID_Harvest_Pickaxe_RockerPunk",
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Pickaxes/Pickaxe_ID_034_RockerPunk",
                    "added": "2019-11-20T12:48:02Z",
                    "shopHistory": ["2018-03-25T00:00:00Z", "2018-03-26T00:00:00Z", "2018-03-27T00:00:00Z", "2018-09-10T00:00:00Z", "2018-10-23T00:00:00Z", "2018-12-13T00:00:00Z", "2019-01-31T00:00:00Z", "2019-03-19T00:00:00Z", "2019-04-16T00:00:00Z", "2019-05-11T00:00:00Z", "2019-06-10T00:00:00Z", "2019-08-08T00:00:00Z", "2019-12-06T00:00:00Z", "2020-02-05T00:00:00Z", "2020-03-13T00:00:00Z", "2020-05-04T00:00:00Z", "2020-06-08T00:00:00Z", "2020-07-12T00:00:00Z"]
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
                "sortPriority": -4,
                "categories": ["Panel 1"],
                "devName": "[VIRTUAL]1 x Driftstream for 800 MtxCurrency",
                "offerId": "v2:/b1816c85ca0f4b67ee7bbe4decb563c063d9f6dacba2f7dcfd203893259fa0ec",
                "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_Glider_ID_157_Drift",
                "items": [{
                    "id": "Glider_ID_157_Drift",
                    "name": "Driftstream",
                    "description": "Prepare for interdimensional drift.",
                    "type": {
                        "value": "glider",
                        "displayValue": "Glider",
                        "backendValue": "AthenaGlider"
                    },
                    "rarity": {
                        "value": "rare",
                        "displayValue": "Rare",
                        "backendValue": "EFortRarity::Rare"
                    },
                    "series": null,
                    "set": {
                        "value": "Drift",
                        "text": "Part of the Drift set.",
                        "backendValue": "Drift"
                    },
                    "introduction": {
                        "chapter": "1",
                        "season": "9",
                        "text": "Introduced in Chapter 1, Season 9.",
                        "backendValue": 9
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/glider_id_157_drift/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/glider_id_157_drift/icon.png",
                        "featured": "https://fortnite-api.com/images/cosmetics/br/glider_id_157_drift/featured.png",
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.Source.ItemShop", "Cosmetics.Set.Drift", "Cosmetics.Filter.Season.9"],
                    "showcaseVideo": "kLWUL25vCsI",
                    "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_Glider_ID_157_Drift",
                    "definitionPath": null,
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Gliders/Glider_ID_157_Drift",
                    "added": "2019-11-20T12:51:01Z",
                    "shopHistory": ["2019-06-25T00:00:00Z", "2019-06-26T00:00:00Z", "2019-07-13T00:00:00Z", "2019-08-19T00:00:00Z", "2019-09-21T00:00:00Z", "2020-07-12T00:00:00Z"]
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
                "sortPriority": -13,
                "categories": ["Panel 3"],
                "devName": "[VIRTUAL]1 x Stage Dive for 800 MtxCurrency",
                "offerId": "v2:/36ddd38c5dab39a73d3ad212b466145dab438ea61453f4f1906e15da0b6e01b4",
                "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_Glider_ID_022_RockerPunk",
                "items": [{
                    "id": "Glider_ID_022_RockerPunk",
                    "name": "Stage Dive",
                    "description": "Dive into the crowd.",
                    "type": {
                        "value": "glider",
                        "displayValue": "Glider",
                        "backendValue": "AthenaGlider"
                    },
                    "rarity": {
                        "value": "rare",
                        "displayValue": "Rare",
                        "backendValue": "EFortRarity::Rare"
                    },
                    "series": null,
                    "set": {
                        "value": "Volume 11",
                        "text": "Part of the Volume 11 set.",
                        "backendValue": "Volume11"
                    },
                    "introduction": {
                        "chapter": "1",
                        "season": "3",
                        "text": "Introduced in Chapter 1, Season 3.",
                        "backendValue": 3
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/glider_id_022_rockerpunk/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/glider_id_022_rockerpunk/icon.png",
                        "featured": "https://fortnite-api.com/images/cosmetics/br/glider_id_022_rockerpunk/featured.png",
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.Source.ItemShop", "Cosmetics.Set.Volume11", "Cosmetics.Filter.Season.3"],
                    "showcaseVideo": "Nw8YQxyOHsw",
                    "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_Glider_ID_022_RockerPunk",
                    "definitionPath": null,
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Gliders/Glider_ID_022_RockerPunk",
                    "added": "2019-11-20T12:51:10Z",
                    "shopHistory": ["2018-03-25T00:00:00Z", "2018-03-26T00:00:00Z", "2018-03-27T00:00:00Z", "2018-04-20T00:00:00Z", "2018-05-03T00:00:00Z", "2018-05-11T00:00:00Z", "2018-05-22T00:00:00Z", "2018-05-31T00:00:00Z", "2018-06-29T00:00:00Z", "2018-09-10T00:00:00Z", "2018-10-23T00:00:00Z", "2018-12-13T00:00:00Z", "2018-12-18T00:00:00Z", "2019-01-03T00:00:00Z", "2019-01-31T00:00:00Z", "2019-03-19T00:00:00Z", "2019-04-16T00:00:00Z", "2019-05-11T00:00:00Z", "2019-06-10T00:00:00Z", "2019-08-08T00:00:00Z", "2019-12-06T00:00:00Z", "2020-02-05T00:00:00Z", "2020-03-13T00:00:00Z", "2020-05-04T00:00:00Z", "2020-06-08T00:00:00Z", "2020-07-12T00:00:00Z"]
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
                "sortPriority": -3,
                "categories": ["Panel 1"],
                "devName": "[VIRTUAL]1 x Kitsune for 500 MtxCurrency",
                "offerId": "v2:/87b3f09aef925191886f526b9df5243cc253afbc596b13ba8921ec2021fbcafc",
                "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_Wrap_088_DriftSummer",
                "items": [{
                    "id": "Wrap_088_DriftSummer",
                    "name": "Kitsune",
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
                        "value": "Drift",
                        "text": "Part of the Drift set.",
                        "backendValue": "Drift"
                    },
                    "introduction": {
                        "chapter": "1",
                        "season": "9",
                        "text": "Introduced in Chapter 1, Season 9.",
                        "backendValue": 9
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/wrap_088_driftsummer/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/wrap_088_driftsummer/icon.png",
                        "featured": "https://fortnite-api.com/images/cosmetics/br/wrap_088_driftsummer/featured.png",
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.UserFacingFlags.Wrap.Animated", "Cosmetics.Set.Drift", "Cosmetics.Source.ItemShop", "Cosmetics.Filter.Season.9"],
                    "showcaseVideo": "Wa9NO0dFQ8g",
                    "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_Wrap_088_DriftSummer",
                    "definitionPath": null,
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/ItemWraps/Wrap_088_DriftSummer",
                    "added": "2019-11-20T12:48:27Z",
                    "shopHistory": ["2019-06-25T00:00:00Z", "2019-06-26T00:00:00Z", "2019-07-13T00:00:00Z", "2019-08-19T00:00:00Z", "2019-09-21T00:00:00Z", "2020-07-12T00:00:00Z"]
                }]
            }, {
                "regularPrice": 500,
                "finalPrice": 500,
                "bundle": null,
                "banner": {
                    "value": "Collect the Set!",
                    "backendValue": "CollectTheSet"
                },
                "giftable": true,
                "refundable": true,
                "sortPriority": -7,
                "categories": ["Panel 2"],
                "devName": "[VIRTUAL]1 x Piña Clobbers for 500 MtxCurrency",
                "offerId": "v2:/b918cd9a4a4db09ac4fbfd9a02a66241eea9c061521dd52d3b97a61d59fff6a3",
                "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_Pickaxe_ID_371_PineappleBandit1H",
                "items": [{
                    "id": "Pickaxe_ID_371_PineappleBandit1H",
                    "name": "Piña Clobbers",
                    "description": "The spiky bat with a pineapple punch.",
                    "type": {
                        "value": "pickaxe",
                        "displayValue": "Harvesting Tool",
                        "backendValue": "AthenaPickaxe"
                    },
                    "rarity": {
                        "value": "uncommon",
                        "displayValue": "Uncommon",
                        "backendValue": "EFortRarity::Uncommon"
                    },
                    "series": null,
                    "set": {
                        "value": "Pineapple Bandit",
                        "text": "Part of the Pineapple Bandit set.",
                        "backendValue": "AppleThief"
                    },
                    "introduction": {
                        "chapter": "2",
                        "season": "2",
                        "text": "Introduced in Chapter 2, Season 2.",
                        "backendValue": 12
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/pickaxe_id_371_pineapplebandit1h/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/pickaxe_id_371_pineapplebandit1h/icon.png",
                        "featured": "https://fortnite-api.com/images/cosmetics/br/pickaxe_id_371_pineapplebandit1h/featured.png",
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.Filter.Season.12", "Cosmetics.Pickaxe.DualWield", "Cosmetics.Source.ItemShop", "Cosmetics.Set.AppleThief"],
                    "showcaseVideo": "Fwe0sKen4tk",
                    "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_Pickaxe_ID_371_PineappleBandit1H",
                    "definitionPath": "FortniteGame/Content/Athena/Items/Weapons/WID_Harvest_Pickaxe_PineappleBandit1H",
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Pickaxes/Pickaxe_ID_371_PineappleBandit1H",
                    "added": "2020-03-03T09:32:28Z",
                    "shopHistory": ["2020-03-08T00:00:00Z", "2020-04-08T00:00:00Z", "2020-07-12T00:00:00Z"]
                }]
            }]
        },
        "daily": {
            "name": "Daily",
            "entries": [{
                "regularPrice": 800,
                "finalPrice": 800,
                "bundle": null,
                "banner": null,
                "giftable": true,
                "refundable": true,
                "sortPriority": 0,
                "categories": ["Daily 4"],
                "devName": "[VIRTUAL]1 x Rock Out for 800 MtxCurrency",
                "offerId": "v2:/4a365719e506236ac5912bf0c536181aa109db872f8a0b1ed9b61a4cfeafc964",
                "displayAssetPath": null,
                "items": [{
                    "id": "EID_RockGuitar",
                    "name": "Rock Out",
                    "description": "Are you ready to rock?!",
                    "type": {
                        "value": "emote",
                        "displayValue": "Emote",
                        "backendValue": "AthenaDance"
                    },
                    "rarity": {
                        "value": "epic",
                        "displayValue": "Epic",
                        "backendValue": "EFortRarity::Epic"
                    },
                    "series": null,
                    "set": {
                        "value": "Volume 11",
                        "text": "Part of the Volume 11 set.",
                        "backendValue": "Volume11"
                    },
                    "introduction": {
                        "chapter": "1",
                        "season": "3",
                        "text": "Introduced in Chapter 1, Season 3.",
                        "backendValue": 3
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/eid_rockguitar/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/eid_rockguitar/icon.png",
                        "featured": null,
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.EmoteType.Dance", "Cosmetics.Source.ItemShop", "Cosmetics.Set.Volume11", "Cosmetics.Filter.Season.3"],
                    "showcaseVideo": "fNGJddJWT70",
                    "displayAssetPath": null,
                    "definitionPath": null,
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Dances/EID_RockGuitar",
                    "added": "2019-11-20T12:49:42Z",
                    "shopHistory": ["2018-04-14T00:00:00Z", "2018-09-10T00:00:00Z", "2018-09-25T00:00:00Z", "2018-10-27T00:00:00Z", "2018-11-25T00:00:00Z", "2018-12-23T00:00:00Z", "2019-03-05T00:00:00Z", "2019-05-02T00:00:00Z", "2019-05-24T00:00:00Z", "2019-06-19T00:00:00Z", "2019-07-12T00:00:00Z", "2020-01-11T00:00:00Z", "2020-02-10T00:00:00Z", "2020-05-05T00:00:00Z", "2020-06-09T00:00:00Z", "2020-07-12T00:00:00Z"]
                }]
            }, {
                "regularPrice": 1200,
                "finalPrice": 1200,
                "bundle": null,
                "banner": null,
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
                    "showcaseVideo": "-0nqlhw8SbY",
                    "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_CID_271_Athena_Commando_F_SushiChef",
                    "definitionPath": "FortniteGame/Content/Athena/Heroes/HID_271_Athena_Commando_F_SushiChef",
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Characters/CID_271_Athena_Commando_F_SushiChef",
                    "added": "2019-11-20T12:50:12Z",
                    "shopHistory": ["2018-11-21T00:00:00Z", "2018-12-22T00:00:00Z", "2019-01-10T00:00:00Z", "2019-02-11T00:00:00Z", "2019-04-01T00:00:00Z", "2019-04-19T00:00:00Z", "2019-05-02T00:00:00Z", "2019-05-29T00:00:00Z", "2019-06-14T00:00:00Z", "2019-12-09T00:00:00Z", "2020-01-30T00:00:00Z", "2020-02-19T00:00:00Z", "2020-04-14T00:00:00Z", "2020-05-14T00:00:00Z", "2020-06-04T00:00:00Z", "2020-07-12T00:00:00Z"]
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
                    "showcaseVideo": "R2VBPjTBxJE",
                    "displayAssetPath": null,
                    "definitionPath": null,
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Backpacks/BID_151_SushiChefFemale",
                    "added": "2019-11-20T12:48:04Z",
                    "shopHistory": ["2020-05-14T00:00:00Z", "2020-06-04T00:00:00Z", "2020-07-12T00:00:00Z"]
                }]
            }, {
                "regularPrice": 800,
                "finalPrice": 800,
                "bundle": null,
                "banner": null,
                "giftable": true,
                "refundable": true,
                "sortPriority": 0,
                "categories": ["Daily 3"],
                "devName": "[VIRTUAL]1 x Studded Axe for 800 MtxCurrency",
                "offerId": "v2:/073eed14634ffd545d9497df19cd3743240d8c37c61a217a9345b464981d40d6",
                "displayAssetPath": null,
                "items": [{
                    "id": "Pickaxe_ID_074_SharpDresser",
                    "name": "Studded Axe",
                    "description": "Edgy.",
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
                        "value": "Sharp Style",
                        "text": "Part of the Sharp Style set.",
                        "backendValue": "SharpDresser"
                    },
                    "introduction": {
                        "chapter": "1",
                        "season": "5",
                        "text": "Introduced in Chapter 1, Season 5.",
                        "backendValue": 5
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/pickaxe_id_074_sharpdresser/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/pickaxe_id_074_sharpdresser/icon.png",
                        "featured": "https://fortnite-api.com/images/cosmetics/br/pickaxe_id_074_sharpdresser/featured.png",
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.Set.SharpDresser", "Cosmetics.Source.ItemShop", "Cosmetics.Filter.Season.5"],
                    "showcaseVideo": "Jw7-aCIBKbg",
                    "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_Pickaxe_ID_074_SharpDresser",
                    "definitionPath": "FortniteGame/Content/Athena/Items/Weapons/WID_Harvest_Pickaxe_SharpDresser",
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Pickaxes/Pickaxe_ID_074_SharpDresser",
                    "added": "2019-11-20T12:50:56Z",
                    "shopHistory": ["2018-07-13T00:00:00Z", "2018-07-14T00:00:00Z", "2018-08-12T00:00:00Z", "2018-09-10T00:00:00Z", "2018-10-07T00:00:00Z", "2018-11-19T00:00:00Z", "2018-12-26T00:00:00Z", "2019-01-29T00:00:00Z", "2019-03-03T00:00:00Z", "2019-03-27T00:00:00Z", "2019-04-01T00:00:00Z", "2019-04-14T00:00:00Z", "2019-05-11T00:00:00Z", "2019-06-05T00:00:00Z", "2019-07-01T00:00:00Z", "2019-07-19T00:00:00Z", "2019-08-01T00:00:00Z", "2019-08-26T00:00:00Z", "2019-10-01T00:00:00Z", "2019-11-16T00:00:00Z", "2019-12-10T00:00:00Z", "2020-02-01T00:00:00Z", "2020-03-03T00:00:00Z", "2020-03-24T00:00:00Z", "2020-04-14T00:00:00Z", "2020-05-07T00:00:00Z", "2020-06-22T00:00:00Z", "2020-07-12T00:00:00Z"]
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
                "devName": "[VIRTUAL]1 x Windmill Floss for 500 MtxCurrency",
                "offerId": "v2:/0ece02423ca8e82c14e4e2e61dc92287e3590bd8586c2a0efc42b9cbb005ddb3",
                "displayAssetPath": null,
                "items": [{
                    "id": "EID_WindmillFloss",
                    "name": "Windmill Floss",
                    "description": "Take it all the way around.",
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
                        "season": "X",
                        "text": "Introduced in Chapter 1, Season X.",
                        "backendValue": 10
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/eid_windmillfloss/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/eid_windmillfloss/icon.png",
                        "featured": null,
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.EmoteType.Dance", "Cosmetics.Source.ItemShop", "phoebe.cosmetic.EID_WindmillFloss", "Cosmetics.Filter.Season.10"],
                    "showcaseVideo": "fIQyfvrMqVs",
                    "displayAssetPath": null,
                    "definitionPath": null,
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Dances/EID_WindmillFloss",
                    "added": "2019-11-20T12:49:41Z",
                    "shopHistory": ["2019-08-10T00:00:00Z", "2019-09-12T00:00:00Z", "2019-10-03T00:00:00Z", "2019-11-09T00:00:00Z", "2019-11-30T00:00:00Z", "2019-12-17T00:00:00Z", "2020-01-15T00:00:00Z", "2020-02-15T00:00:00Z", "2020-03-09T00:00:00Z", "2020-03-31T00:00:00Z", "2020-04-26T00:00:00Z", "2020-05-26T00:00:00Z", "2020-05-26T14:00:00Z", "2020-06-16T00:00:00Z", "2020-07-12T00:00:00Z"]
                }]
            }, {
                "regularPrice": 800,
                "finalPrice": 800,
                "bundle": null,
                "banner": null,
                "giftable": true,
                "refundable": true,
                "sortPriority": 0,
                "categories": ["Daily 2"],
                "devName": "[VIRTUAL]1 x Commando  for 800 MtxCurrency",
                "offerId": "v2:/58b15ab49af4a592b570d79674399093bcde35b3518f8ddebcfc98cdd96714a7",
                "displayAssetPath": null,
                "items": [{
                    "id": "CID_016_Athena_Commando_F",
                    "name": "Commando",
                    "description": "Uncommon commando outfit.",
                    "type": {
                        "value": "outfit",
                        "displayValue": "Outfit",
                        "backendValue": "AthenaCharacter"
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
                        "season": "1",
                        "text": "Introduced in Chapter 1, Season 1.",
                        "backendValue": 1
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/cid_016_athena_commando_f/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/cid_016_athena_commando_f/icon.png",
                        "featured": null,
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.Source.ItemShop", "Cosmetics.Filter.Season.1"],
                    "showcaseVideo": "HB2HjFRI9Ok",
                    "displayAssetPath": null,
                    "definitionPath": "FortniteGame/Content/Athena/Heroes/HID_016_Athena_Commando_F",
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Characters/CID_016_Athena_Commando_F",
                    "added": "2019-11-20T12:50:30Z",
                    "shopHistory": ["2017-11-11T00:00:00Z", "2017-11-14T00:00:00Z", "2017-11-16T00:00:00Z", "2017-11-18T00:00:00Z", "2017-11-19T00:00:00Z", "2017-11-23T00:00:00Z", "2017-12-02T00:00:00Z", "2018-03-14T00:00:00Z", "2018-05-15T00:00:00Z", "2018-06-19T00:00:00Z", "2018-07-06T00:00:00Z", "2018-07-26T00:00:00Z", "2018-08-06T00:00:00Z", "2018-08-24T00:00:00Z", "2018-09-06T00:00:00Z", "2018-10-08T00:00:00Z", "2018-10-22T00:00:00Z", "2018-11-14T00:00:00Z", "2018-11-27T00:00:00Z", "2018-12-26T00:00:00Z", "2019-01-08T00:00:00Z", "2019-02-12T00:00:00Z", "2019-03-22T00:00:00Z", "2019-05-29T00:00:00Z", "2019-06-25T00:00:00Z", "2019-08-11T00:00:00Z", "2019-09-03T00:00:00Z", "2019-09-22T00:00:00Z", "2019-10-12T00:00:00Z", "2019-11-03T00:00:00Z", "2019-12-03T00:00:00Z", "2019-12-28T00:00:00Z", "2020-01-22T00:00:00Z", "2020-02-16T00:00:00Z", "2020-03-17T00:00:00Z", "2020-04-12T00:00:00Z", "2020-05-17T00:00:00Z", "2020-06-16T00:00:00Z", "2020-07-12T00:00:00Z"]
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
                "devName": "[VIRTUAL]1 x Hang Loose for 200 MtxCurrency",
                "offerId": "v2:/8e99e24c92a05289a95489552a3c7f3a9cccad4402aea38b4a1f2a10ebe7d718",
                "displayAssetPath": null,
                "items": [{
                    "id": "EID_Shaka",
                    "name": "Hang Loose",
                    "description": "Take it easy.",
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
                        "season": "9",
                        "text": "Introduced in Chapter 1, Season 9.",
                        "backendValue": 9
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/eid_shaka/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/eid_shaka/icon.png",
                        "featured": null,
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.EmoteType.Dance", "Cosmetics.Source.ItemShop", "Cosmetics.Filter.Season.9"],
                    "showcaseVideo": "3a3Mbrbvtrs",
                    "displayAssetPath": null,
                    "definitionPath": null,
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Dances/EID_Shaka",
                    "added": "2019-11-20T12:49:42Z",
                    "shopHistory": ["2019-06-25T00:00:00Z", "2019-07-15T00:00:00Z", "2019-10-13T00:00:00Z", "2020-07-12T00:00:00Z"]
                }]
            }]
        },
        "specialFeatured": {
            "name": "Special Offers",
            "entries": [{
                "regularPrice": 1500,
                "finalPrice": 1500,
                "bundle": null,
                "banner": null,
                "giftable": true,
                "refundable": true,
                "sortPriority": -6,
                "categories": ["Panel 2"],
                "devName": "[VIRTUAL]1 x Darkheart, 1 x Heartless Wings for 1500 MtxCurrency",
                "offerId": "v2:/8cdabf40b05f747ffe5ac5af20939edaa3e409f875b5fa90bdf976728d940b77",
                "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_CID_799_Athena_Commando_F_CupidDark",
                "items": [{
                    "id": "CID_799_Athena_Commando_F_CupidDark",
                    "name": "Darkheart",
                    "description": "Statuesque heart breaker.",
                    "type": {
                        "value": "outfit",
                        "displayValue": "Outfit",
                        "backendValue": "AthenaCharacter"
                    },
                    "rarity": {
                        "value": "dark",
                        "displayValue": "DARK SERIES",
                        "backendValue": "EFortRarity::Epic"
                    },
                    "series": {
                        "value": "DARK SERIES",
                        "image": "https://fortnite-api.com/images/cosmetics/br/series/cubeseries.png",
                        "backendValue": "CUBESeries"
                    },
                    "set": {
                        "value": "Team Heartbreak",
                        "text": "Part of the Team Heartbreak set.",
                        "backendValue": "GroupAgony"
                    },
                    "introduction": {
                        "chapter": "2",
                        "season": "3",
                        "text": "Introduced in Chapter 2, Season 3.",
                        "backendValue": 13
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/cid_799_athena_commando_f_cupiddark/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/cid_799_athena_commando_f_cupiddark/icon.png",
                        "featured": "https://fortnite-api.com/images/cosmetics/br/cid_799_athena_commando_f_cupiddark/featured.png",
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.Source.ItemShop", "Cosmetics.Filter.Season.13", "Cosmetics.Set.GroupAgony"],
                    "showcaseVideo": "7YRXZl1CHTE",
                    "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_CID_799_Athena_Commando_F_CupidDark",
                    "definitionPath": "FortniteGame/Content/Athena/Heroes/HID_799_Athena_Commando_F_CupidDark",
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Characters/CID_799_Athena_Commando_F_CupidDark",
                    "added": "2020-06-30T06:09:08Z",
                    "shopHistory": ["2020-07-11T00:00:00Z", "2020-07-12T00:00:00Z"]
                }, {
                    "id": "BID_551_CupidDarkFemale",
                    "name": "Heartless Wings",
                    "description": "Heartbreakingly flappy.",
                    "type": {
                        "value": "backpack",
                        "displayValue": "Back Bling",
                        "backendValue": "AthenaBackpack"
                    },
                    "rarity": {
                        "value": "dark",
                        "displayValue": "DARK SERIES",
                        "backendValue": "EFortRarity::Epic"
                    },
                    "series": {
                        "value": "DARK SERIES",
                        "image": "https://fortnite-api.com/images/cosmetics/br/series/cubeseries.png",
                        "backendValue": "CUBESeries"
                    },
                    "set": {
                        "value": "Team Heartbreak",
                        "text": "Part of the Team Heartbreak set.",
                        "backendValue": "GroupAgony"
                    },
                    "introduction": {
                        "chapter": "2",
                        "season": "3",
                        "text": "Introduced in Chapter 2, Season 3.",
                        "backendValue": 13
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/bid_551_cupiddarkfemale/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/bid_551_cupiddarkfemale/icon.png",
                        "featured": null,
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.Source.ItemShop", "Cosmetics.Filter.Season.13", "Cosmetics.Set.GroupAgony"],
                    "showcaseVideo": null,
                    "displayAssetPath": null,
                    "definitionPath": null,
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Backpacks/BID_551_CupidDarkFemale",
                    "added": "2020-06-30T06:09:08Z",
                    "shopHistory": ["2020-07-11T00:00:00Z", "2020-07-12T00:00:00Z"]
                }]
            }, {
                "regularPrice": 2000,
                "finalPrice": 2000,
                "bundle": null,
                "banner": {
                    "value": "Pickaxe Included!",
                    "backendValue": "PickaxeIncluded"
                },
                "giftable": true,
                "refundable": true,
                "sortPriority": -1,
                "categories": ["Panel 1"],
                "devName": "[VIRTUAL]1 x Captain America, 1 x Proto-Adamantium Shield, 1 x Proto-Adamantium Shield for 2000 MtxCurrency",
                "offerId": "v2:/5c87c543d74ffa7b7e02058387908f5285afe87a1540c94bf9e5b2157fc0640b",
                "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_CID_807_Athena_Commando_M_CandyApple_B1U7X",
                "items": [{
                    "id": "CID_807_Athena_Commando_M_CandyApple_B1U7X",
                    "name": "Captain America",
                    "description": "Super soldier Steve Rogers stands as an enduring sentinel of liberty.",
                    "type": {
                        "value": "outfit",
                        "displayValue": "Outfit",
                        "backendValue": "AthenaCharacter"
                    },
                    "rarity": {
                        "value": "marvel",
                        "displayValue": "MARVEL SERIES",
                        "backendValue": "EFortRarity::Epic"
                    },
                    "series": {
                        "value": "MARVEL SERIES",
                        "image": null,
                        "backendValue": "MarvelSeries"
                    },
                    "set": {
                        "value": "Avengers",
                        "text": "Part of the Avengers set.",
                        "backendValue": "AshtonBoardwalk"
                    },
                    "introduction": {
                        "chapter": "2",
                        "season": "3",
                        "text": "Introduced in Chapter 2, Season 3.",
                        "backendValue": 13
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/cid_807_athena_commando_m_candyapple_b1u7x/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/cid_807_athena_commando_m_candyapple_b1u7x/icon.png",
                        "featured": "https://fortnite-api.com/images/cosmetics/br/cid_807_athena_commando_m_candyapple_b1u7x/featured.png",
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.Source.ItemShop", "Cosmetics.Filter.Season.13", "Cosmetics.Set.AshtonBoardwalk"],
                    "showcaseVideo": "p-bxqi30cGU",
                    "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_CID_807_Athena_Commando_M_CandyApple_B1U7X",
                    "definitionPath": "FortniteGame/Content/Athena/Heroes/HID_807_Athena_Commando_M_CandyApple",
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Characters/CID_807_Athena_Commando_M_CandyApple_B1U7X",
                    "added": "2020-07-03T00:00:00Z",
                    "shopHistory": ["2020-07-03T00:00:00Z", "2020-07-04T00:00:00Z", "2020-07-05T00:00:00Z", "2020-07-06T00:00:00Z", "2020-07-07T00:00:00Z", "2020-07-08T00:00:00Z", "2020-07-09T00:00:00Z", "2020-07-10T00:00:00Z", "2020-07-11T00:00:00Z", "2020-07-12T00:00:00Z"]
                }, {
                    "id": "BID_560_CandyApple_WTXXO",
                    "name": "Proto-Adamantium Shield",
                    "description": "Captain America's shield is as indestructible as his will.",
                    "type": {
                        "value": "backpack",
                        "displayValue": "Back Bling",
                        "backendValue": "AthenaBackpack"
                    },
                    "rarity": {
                        "value": "marvel",
                        "displayValue": "MARVEL SERIES",
                        "backendValue": "EFortRarity::Epic"
                    },
                    "series": {
                        "value": "MARVEL SERIES",
                        "image": null,
                        "backendValue": "MarvelSeries"
                    },
                    "set": {
                        "value": "Avengers",
                        "text": "Part of the Avengers set.",
                        "backendValue": "AshtonBoardwalk"
                    },
                    "introduction": {
                        "chapter": "2",
                        "season": "3",
                        "text": "Introduced in Chapter 2, Season 3.",
                        "backendValue": 13
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/bid_560_candyapple_wtxxo/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/bid_560_candyapple_wtxxo/icon.png",
                        "featured": null,
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.Source.ItemShop", "Cosmetics.Filter.Season.13", "Cosmetics.Set.AshtonBoardwalk"],
                    "showcaseVideo": null,
                    "displayAssetPath": null,
                    "definitionPath": null,
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Backpacks/BID_560_CandyApple_WTXXO",
                    "added": "2020-07-03T00:00:00Z",
                    "shopHistory": ["2020-07-03T00:00:00Z", "2020-07-04T00:00:00Z", "2020-07-05T00:00:00Z", "2020-07-06T00:00:00Z", "2020-07-07T00:00:00Z", "2020-07-08T00:00:00Z", "2020-07-09T00:00:00Z", "2020-07-10T00:00:00Z", "2020-07-11T00:00:00Z", "2020-07-12T00:00:00Z"]
                }, {
                    "id": "Pickaxe_ID_420_CandyAppleSour_JXBZA",
                    "name": "Proto-Adamantium Shield",
                    "description": "Captain America's shield is as indestructible as his will.",
                    "type": {
                        "value": "pickaxe",
                        "displayValue": "Harvesting Tool",
                        "backendValue": "AthenaPickaxe"
                    },
                    "rarity": {
                        "value": "marvel",
                        "displayValue": "MARVEL SERIES",
                        "backendValue": "EFortRarity::Epic"
                    },
                    "series": {
                        "value": "MARVEL SERIES",
                        "image": null,
                        "backendValue": "MarvelSeries"
                    },
                    "set": {
                        "value": "Avengers",
                        "text": "Part of the Avengers set.",
                        "backendValue": "AshtonBoardwalk"
                    },
                    "introduction": {
                        "chapter": "2",
                        "season": "3",
                        "text": "Introduced in Chapter 2, Season 3.",
                        "backendValue": 13
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/pickaxe_id_420_candyapplesour_jxbza/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/pickaxe_id_420_candyapplesour_jxbza/icon.png",
                        "featured": "https://fortnite-api.com/images/cosmetics/br/pickaxe_id_420_candyapplesour_jxbza/featured.png",
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.Filter.Season.13", "Cosmetics.Source.ItemShop", "Cosmetics.Set.AshtonBoardwalk"],
                    "showcaseVideo": null,
                    "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_Pickaxe_ID_420_CandyAppleSour",
                    "definitionPath": "FortniteGame/Content/Athena/Items/Weapons/WID_Harvest_Pickaxe_CandyAppleSour",
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Pickaxes/Pickaxe_ID_420_CandyAppleSour_JXBZA",
                    "added": "2020-07-03T00:00:00Z",
                    "shopHistory": ["2020-07-03T00:00:00Z", "2020-07-04T00:00:00Z", "2020-07-05T00:00:00Z", "2020-07-06T00:00:00Z", "2020-07-07T00:00:00Z", "2020-07-08T00:00:00Z", "2020-07-09T00:00:00Z", "2020-07-10T00:00:00Z", "2020-07-11T00:00:00Z", "2020-07-12T00:00:00Z"]
                }]
            }, {
                "regularPrice": 300,
                "finalPrice": 300,
                "bundle": null,
                "banner": {
                    "value": "Collect the Set!",
                    "backendValue": "CollectTheSet"
                },
                "giftable": true,
                "refundable": true,
                "sortPriority": -2,
                "categories": ["Panel 1"],
                "devName": "[VIRTUAL]1 x Grand Salute for 300 MtxCurrency",
                "offerId": "v2:/6ab15fb50c05fddda89b729cdac2be0c62b51657a1aed9a6c7d0a081cb85cbed",
                "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_EID_Fireworks",
                "items": [{
                    "id": "EID_Fireworks_WKX2W",
                    "name": "Grand Salute",
                    "description": "A salute to all heroes.",
                    "type": {
                        "value": "emote",
                        "displayValue": "Emote",
                        "backendValue": "AthenaDance"
                    },
                    "rarity": {
                        "value": "marvel",
                        "displayValue": "MARVEL SERIES",
                        "backendValue": "EFortRarity::Epic"
                    },
                    "series": {
                        "value": "MARVEL SERIES",
                        "image": null,
                        "backendValue": "MarvelSeries"
                    },
                    "set": {
                        "value": "Avengers",
                        "text": "Part of the Avengers set.",
                        "backendValue": "AshtonBoardwalk"
                    },
                    "introduction": {
                        "chapter": "2",
                        "season": "3",
                        "text": "Introduced in Chapter 2, Season 3.",
                        "backendValue": 13
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/eid_fireworks_wkx2w/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/eid_fireworks_wkx2w/icon.png",
                        "featured": "https://fortnite-api.com/images/cosmetics/br/eid_fireworks_wkx2w/featured.png",
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.EmoteType.Dance", "Cosmetics.Source.ItemShop", "Cosmetics.Filter.Season.13", "Cosmetics.Set.AshtonBoardwalk"],
                    "showcaseVideo": "IntyXGvu98Q",
                    "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_EID_Fireworks",
                    "definitionPath": null,
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Dances/EID_Fireworks_WKX2W",
                    "added": "2020-07-03T00:00:00Z",
                    "shopHistory": ["2020-07-03T00:00:00Z", "2020-07-04T00:00:00Z", "2020-07-05T00:00:00Z", "2020-07-06T00:00:00Z", "2020-07-07T00:00:00Z", "2020-07-08T00:00:00Z", "2020-07-09T00:00:00Z", "2020-07-10T00:00:00Z", "2020-07-11T00:00:00Z", "2020-07-12T00:00:00Z"]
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
                "devName": "[VIRTUAL]1 x Bewitching Blades for 800 MtxCurrency",
                "offerId": "v2:/61c58371ab7e295cd6c4d2afa0edfe669ba99df624afce35848bc26dc9a7e48d",
                "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_Pickaxe_ID_418_CupidDarkFemale1H",
                "items": [{
                    "id": "Pickaxe_ID_418_CupidDarkFemale1H",
                    "name": "Bewitching Blades",
                    "description": "They'll take your breath away.",
                    "type": {
                        "value": "pickaxe",
                        "displayValue": "Harvesting Tool",
                        "backendValue": "AthenaPickaxe"
                    },
                    "rarity": {
                        "value": "dark",
                        "displayValue": "DARK SERIES",
                        "backendValue": "EFortRarity::Rare"
                    },
                    "series": {
                        "value": "DARK SERIES",
                        "image": "https://fortnite-api.com/images/cosmetics/br/series/cubeseries.png",
                        "backendValue": "CUBESeries"
                    },
                    "set": {
                        "value": "Team Heartbreak",
                        "text": "Part of the Team Heartbreak set.",
                        "backendValue": "GroupAgony"
                    },
                    "introduction": {
                        "chapter": "2",
                        "season": "3",
                        "text": "Introduced in Chapter 2, Season 3.",
                        "backendValue": 13
                    },
                    "images": {
                        "smallIcon": "https://fortnite-api.com/images/cosmetics/br/pickaxe_id_418_cupiddarkfemale1h/smallicon.png",
                        "icon": "https://fortnite-api.com/images/cosmetics/br/pickaxe_id_418_cupiddarkfemale1h/icon.png",
                        "featured": "https://fortnite-api.com/images/cosmetics/br/pickaxe_id_418_cupiddarkfemale1h/featured.png",
                        "other": null
                    },
                    "variants": null,
                    "gameplayTags": ["Cosmetics.Pickaxe.DualWield", "Cosmetics.Filter.Season.13", "Cosmetics.Source.ItemShop", "Cosmetics.Set.GroupAgony"],
                    "showcaseVideo": "etjLD9eNQXU",
                    "displayAssetPath": "FortniteGame/Content/Catalog/DisplayAssets/DA_Featured_Pickaxe_ID_418_CupidDarkFemale1H",
                    "definitionPath": "FortniteGame/Content/Athena/Items/Weapons/WID_Harvest_Pickaxe_CupidDarkFemale1H",
                    "path": "FortniteGame/Content/Athena/Items/Cosmetics/Pickaxes/Pickaxe_ID_418_CupidDarkFemale1H",
                    "added": "2020-06-30T06:09:08Z",
                    "shopHistory": ["2020-07-11T00:00:00Z", "2020-07-12T00:00:00Z"]
                }]
            }]
        },
        "specialDaily": null,
        "votes": null,
        "voteWinners": null
    }
}
```