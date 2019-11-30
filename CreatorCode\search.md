# Example Methods <br> └ **Fortnite.CreatorCodeSearch(query)**
* slug [String] - slug-> `"example"` (Required)


***

```JavaScript
Fortnite.CreatorCodeSearch("example")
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
    "id":"239593b6bbaf41f28475685f5d0b72d8",
    "slug":"example",
    "displayName":"ΕXΑMPLΕ",
    "status":"ACTIVE",
    "verified":false
  }
}
```