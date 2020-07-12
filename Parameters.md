
# Example Methods <br> └ **Fortnite.Parameters()**


```JavaScript
Fortnite.Parameters()
.then(res => {
  console.log(res);
}).catch(err => {
  console.log(err);
});
```

# Result

```JSON 
[{
    "Name": "language",
    "Type": "string",
    "Description": "Sets the output language",
    "Default": "en",
    "Required": "no"
}, {
    "Name": "searchLanguage",
    "Type": "string",
    "Description": "Sets the search language",
    "Default": "en",
    "Required": "no"
}, {
    "Name": "matchMethod",
    "Type": "string",
    "Description": "Sets the match method for strings\n (full / contains / starts / ends)",
    "Default": "full",
    "Required": "no"
}, {
    "Name": "id",
    "Type": "string",
    "Description": "Sets the id",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "name",
    "Type": "string",
    "Description": "Sets the name",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "description",
    "Type": "string",
    "Description": "Sets the description",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "type",
    "Type": "string",
    "Description": "Sets the type",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "displayType",
    "Type": "string",
    "Description": "Sets the display type",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "backendType",
    "Type": "string",
    "Description": "Sets the backend type",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "rarity",
    "Type": "string",
    "Description": "Sets the rarity",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "displayRarity",
    "Type": "string",
    "Description": "Sets the display rarity",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "backendRarity",
    "Type": "string",
    "Description": "Sets the backend rarity",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "hasSeries",
    "Type": "boolean",
    "Description": "Sets whether there is a series",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "series",
    "Type": "string",
    "Description": "Sets the series",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "backendSeries",
    "Type": "string",
    "Description": "Sets the backend series",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "hasSet",
    "Type": "boolean",
    "Description": "Sets whether there is a set",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "set",
    "Type": "string",
    "Description": "Sets the set",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "setText",
    "Type": "string",
    "Description": "Sets the set text",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "backendSet",
    "Type": "string",
    "Description": "Sets the backend set",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "hasIntroduction",
    "Type": "boolean",
    "Description": "Sets whether there is an introduction",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "introductionChapter",
    "Type": "string",
    "Description": "Sets the introduction chapter",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "introductionSeason",
    "Type": "string",
    "Description": "Sets the introduction season",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "hasFeaturedImage",
    "Type": "boolean",
    "Description": "Sets whether there is a featuredImage",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "hasVariants",
    "Type": "boolean",
    "Description": "Sets whether there are variants",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "hasGameplayTags",
    "Type": "boolean",
    "Description": "Sets whether there are gameplay tags",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "gameplayTag",
    "Type": "string",
    "Description": "Sets the gameplay tag",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "added",
    "Type": "unix timestamp",
    "Description": "Sets the added date",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "addedSince",
    "Type": "unix timestamp",
    "Description": "Sets the date since it was added",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "unseenFor",
    "Type": "integer",
    "Description": "Sets for how long its unseen",
    "Default": "none",
    "Required": "yes"
}, {
    "Name": "lastAppearance",
    "Type": "unix timestamp",
    "Description": "Sets the last appearance date",
    "Default": "none",
    "Required": "yes"
}]
```