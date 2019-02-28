# API

Will returns JSON structured like this:

✅Success 200
```js
{
  success: true,
  payload: Object | Array,
}
```

🚫Error 4xx
```js
{
  success: false,
  message: 'Something went wrong',
}
```
