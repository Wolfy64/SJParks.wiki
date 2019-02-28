# Post

`/api/subscribe`
> Subscribe a phone to a list of parks.
```js
{
  phone: String,
  addParks: [String],
}
```
> Response(exemple):
```
{
  phone: "123-456-7890",
  addParks: ["park1._id", "park2._id", ...],
}

```