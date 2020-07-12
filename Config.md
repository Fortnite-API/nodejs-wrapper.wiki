# Installation
`
npm i fortnite-api-com --save
`

# Config
`apikey` (Required)

**The API-Key are available for more information join the discord.**

<a href="https://discord.gg/AqzEcMm" target="_blank"><img src="https://img.shields.io/badge/dynamic/json.svg?style=flat-square&label=Join%20Fortnite-API&colorB=7289DA&url=https://discordapp.com/api/servers/445203868624748555/embed.json&query=$.members.length&suffix=%20Members%20online&logo=discord" alt="Join Fortnite-API"></a>

***

`language` (Required)

**Once you have defined the default language you are not obliged to put it in the functions.**
> **`fortnite.Shop()` it will use the default language<br>
> `Fortnite.BRShop("ja")` he will use the language "ja"**

***

```JavaScript
const FortniteAPI = require('fortnite-api-com');

const config = {
  apikey: "API-Key",
  language: "en",
  debug: true
};

var Fortnite = new FortniteAPI(config);
```

# Try it !

```JavaScript
Fortnite.AES()
.then(res => {
  console.log(res);
}).catch(err => {
  console.log(err);
});
```