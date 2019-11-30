# Example Methods <br> └ **Fortnite.NewsCreative(lang)**
* lang [String] - Language -> `"en"`


***

```JavaScript
Fortnite.NewsCreative("en")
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
    "language":"en-US",
    "title":"Creativenews",
    "lastModified":"2019-11-29T23:50:07.518Z",
    "messages":[
      {
        "image":"https://cdn2.unrealengine.com/Fortnite/fortnite-game/creativenews/v1111/frosty-1024x512-951e2dcfeca3a913adb5c560b4865001dc2f1ee5.jpg",
        "hidden":false,
        "messageType":null,
        "type":"CommonUI Simple Message Base",
        "adspace":"NEW!",
        "spotlight":false,
        "title":"#FrostyFortnite",
        "body":"Winter is near...\nShare your seasonal creations using #FrostyFortnite for a chance to be featured."
      },
      {
        "image":"https://cdn2.unrealengine.com/Fortnite/fortnite-game/creativenews/v1121/vertex-1024x512-89345c534bc635e9235c7a10486e298eb99fe2b6.jpg",
        "hidden":false,
        "messageType":null,
        "type":"CommonUI Simple Message Base",
        "adspace":null,
        "spotlight":false,
        "title":"From beyond the point of no return.",
        "body":"The Vertex Set -- Available in the Item Shop now!"
      },
      {
        "image":"https://cdn2.unrealengine.com/Fortnite/fortnite-game/creativenews/v1120/map-1024x512-da8d1e2acf3853d9a13ae0d39a869b40b1986ff1.jpg",
        "hidden":false,
        "messageType":null,
        "type":"CommonUI Simple Message Base",
        "adspace":"NEW!",
        "spotlight":false,
        "title":"Map Indicator",
        "body":"Create custom POIs (Points of Interest) for your island that will show on your minimap and Overview map!"
      },
      {
        "image":"https://cdn2.unrealengine.com/Fortnite/fortnite-game/creativenews/v1120/elim-1024x512-fe2b5d2d6a22c20fde2a53e72c14fa9b5e11970d.jpg",
        "hidden":false,
        "messageType":null,
        "type":"CommonUI Simple Message Base",
        "adspace":"NEW!",
        "spotlight":false,
        "title":"Elimination Manager",
        "body":"Allows for more options on what players drop when eliminated."
      },
      {
        "image":"https://cdn2.unrealengine.com/Fortnite/fortnite-game/creativenews/v11/Featured-1024x512-420d180a4ab76ab990ea64c4ed8758605ed6b883.jpg",
        "hidden":false,
        "messageType":null,
        "type":"CommonUI Simple Message Base",
        "adspace":"NEW!",
        "spotlight":false,
        "title":"Featured Hubs",
        "body":"Explore new Featured Hubs built by the community. Try building your own! Submit your creations for the chance to see your Hub take center stage."
      }
    ]
  }
}
```