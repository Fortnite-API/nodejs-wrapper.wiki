# Example Methods <br> └ **Fortnite.CreatorCodeSearchAll(query)**
* slug [String] - slug-> `"example"` (Required)


***

```JavaScript
Fortnite.CreatorCodeSearchAll("example")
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
  "data":[
    {
      "id":"239593b6bbaf41f28475685f5d0b72d8",
      "slug":"example",
      "displayName":"ΕXΑMPLΕ",
      "status":"ACTIVE",
      "verified":false
    },
    {
      "id":"b68f9802737c44ffa7ddc8039b5de1d0",
      "slug":"example000",
      "displayName":"Example000",
      "status":"ACTIVE",
      "verified":false
    },
    {
      "id":"1734148676bb49a680f4ee8164a31592",
      "slug":"example2901",
      "displayName":"ExamPle2901",
      "status":"ACTIVE",
      "verified":false
    },
    {
      "id":"21da6eef47bb40cabc6894573d544e31",
      "slug":"examplefn",
      "displayName":"ExampleFN",
      "status":"ACTIVE",
      "verified":false
    },
    {
      "id":"7d44be7d03554dce8449b091f34258de",
      "slug":"example_titis",
      "displayName":"EXAMPLE_Titis",
      "status":"ACTIVE",
      "verified":false
    },
    {
      "id":"168d0324349045dd83fa80445825a1ce",
      "slug":"example_tm",
      "displayName":"Example_TM",
      "status":"ACTIVE",
      "verified":false
    }
  ]
}
```