# API

All requests return JSON object structured like this:

✅Success 200
```javascript
{
  success: true,
  payload: Mixed,
}
```

⛔️Error 4xx
```javascript
{
  success: false,
  message: String,
}
```

***

## Get 

⬆️`/auth` Check if user is Authenticated

📦Payload:
```
{
   _id: String,
}
```

***

⬆️`/logout` This will logout current admin (i.e. destroy token) and redirect to login page

🚫No Payload

***

⬆️`/api/parks` 
Fetch the list of all parks in JSON format from the payload

📦Payload is an array of::
```javascript
{
   _id: String,
   code: String,
   name: String
}
```

***

## Post

⬆️`/login` 
This will authenticate a user provided email and password
```javascript
{
   email: String,
   password: String,
}
```
🚫No Payload

***

⬆️`/api/subscribe`
Subscribe a phone to a list of parks.
```js
{
  phone: String,
  addParks: [String],
}
```
📦Payload(exemple):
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
