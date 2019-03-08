# node js http request using callback
***
## AIM
1. Am making a requet to mapbox api to retrieve user's logitude, latitude and other information when a user enters his/her location

2. The only way a user can get the above info is the type in a search query, so i made that search term an arguement a user will pass into it
```javascript
const geocode = 'https://api.mapbox.com/geocoding/v5/mapbox.places/' + address + '.json?access_token=pk.eyJ1IjoidHdlbmVib2FoIiwiYSI6ImNqc3JqcXp1aTFqZ3I0NHN6eWx1emJxYTEifQ.WsB6CDI8nv3ge21eTNYv-A';
```
3. I created a function geocode which will accept the address from the user and a callback. After the address has been provided then I pass that data to the callback to fetch the data from the mapbox api

```javascript
const geocode = (address, callback) => {

}
```



