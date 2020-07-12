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

# Result

```JSON 
{
    "status": 200,
    "data": {
        "build": "++Fortnite+Release-13.20-CL-13777676-Windows",
        "mainKey": "7f851d7e72c27cb0bfd76878e249801373dec3c40707af9a0c93fd7fc5153dbf",
        "dynamicKeys": [{
            "pakFilename": "pakchunk1000-WindowsClient.pak",
            "pakGuid": "02421097082555483CA9524F79EF7687",
            "key": "7bdc194f9ff62879a96f0e8a8d1f2ee2ea37886d343bddbe3c064c6e4d3d6b7c"
        }, {
            "pakFilename": "pakchunk1006-WindowsClient.pak",
            "pakGuid": "58B5E58B5C848D31BC6A2F3F3514879E",
            "key": "7dec1e6b26ce85b7680555f97064ceaa5c788dfdc674f98a6a711f726dedb943"
        }, {
            "pakFilename": "pakchunk1010-WindowsClient.pak",
            "pakGuid": "925BD833E71FF05FB73136BF57189C5C",
            "key": "5ac5d9a4cff5f8f4fec73a2b2faf392795c1d5da6fbfc20ea4e79e036465d731"
        }, {
            "pakFilename": "pakchunk1011-WindowsClient.pak",
            "pakGuid": "B66EED5CA4F4ED75170872E30B9B0E23",
            "key": "ac74fcfeecdc659d0437153d7712a9afe71d01a8d9e4be54d20787b7a3686612"
        }, {
            "pakFilename": "pakchunk1013-WindowsClient.pak",
            "pakGuid": "CBAC886CCED55EEAEDC0D4BED9588035",
            "key": "fb96cb91bf492482413eb571cef7e16f40a4294e084dff12251446d78533c9f2"
        }],
        "updated": "2020-06-30T06:09:01Z"
    }
}
```