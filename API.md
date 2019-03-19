# API

All requests return JSON object structured like this:

✅Success 200
```javascript
{
  success: true,
  payload: Mixed,
}
```

🚫Error 4xx
```javascript
{
  success: false,
  message: String,
}
```

***

## Get 

`/api/parks` 
Fetch the list of all parks in JSON format from the payload
```javascript
{
   _id: String,
   code: String,
   name: String
}
```

***

## Post

`/login` 
This will authenticate a user provided email and password
```javascript
{
   email: String,
   password: String,
}

```
`/api/subscribe`
Subscribe a phone to a list of parks.
```js
{
  phone: String,
  addParks: [String],
}
```
Response(exemple):
```
{
  phone: "123-456-7890",
  addParks: ["park1._id", "park2._id", ...],
}

```

***

## Delete

***

## Put
