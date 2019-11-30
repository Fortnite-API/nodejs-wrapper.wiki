# Example Methods <br> └ **Fortnite.CreatorCode(query)**
* slug [String] - slug-> `"TFUE"` (Required)


***

```JavaScript
Fortnite.CreatorCode("TFUE")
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
    "id":"cc2b2f7599ad4ef49d4e4be532cbb021",
    "slug":"tfue",
    "displayName":"ScuffedName Tfue",
    "status":"ACTIVE",
    "verified":false
  }
}
```