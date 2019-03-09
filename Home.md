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
const geocode = 'https://api.mapbox.com/geocoding/v5/mapbox.places/' + address + '.json?access_token=pk.eyJ1IjoidHdlbmVib2FoIiwiYSI6ImNqc3JqcXp1aTFqZ3I0NHN6eWx1emJxYTEifQ.WsB6CDI8nv3ge21eTNYv-A';
request({url:geocode, json:true}, (error, response) => {
  if(error) {
    callback('Unable to connect to location services!', undefined); >  This means we are calling the first arguement which is error. This is very important
  }else if(response.body.features.length === 0) {
    callback('Unable to find location. Try another search', undefined)
  }else {
    callback({
      latitude: response.body.features[0].center[0],
      longitude: response.body.features[0].center[0],
      location: response.body.features[0].place_name
    })
  }
})
}
```
This geocode function is not responsible for displaying the data because callback are asynchronous but we define all the data we want from the api inside the callback.

### Consuming data from a callback

```javascript
geocode('kumasi ghana', (error, data) => {
    
     console.log('Problem', error);
     console.log('Data', data);
})
```
_Here you can see that the error arguement inside this function represent the outcome from our main function and the data also represent the response in the main function_

# Callback chaining
This project is determining weather condition in a location. In this i use two api, one Api determines the weather condition thus darksky forcast. This require the user to enter it's location latitude and longitude to be able to access their data but not all users know their latitude and longitude so i use another Api call mapbox , This accept a user location name and convert it into latitude so in this i have to use callback chaining

```javscript
geocode('Tafo kumasi', (error, data)=>{
  if(error) {
    return console.log(error)
  }

  forcast(data.latitude, data.longitude, (error, forcastData) =>{
   console.log(data.location);
   console.log(forcastData)
  })
});

```
## Explanation
In the above code i have two functions thus geocode and forcast. The geocode is the api call to mapbox to convert user location to latitude and longitude. Since the forcast function too need these geocode will pass these to forcast to fetch for weather. All the two functions has been already defined. 

The geocode arguement (error, data) has already been difined. The error represent error and the data represent the success so to use these you just call them