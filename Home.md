# node js http request using callback

```javascript
const geocode = (address, callback) => {
const geocode = 'https://api.mapbox.com/geocoding/v5/mapbox.places/' + address + '.json?access_token=pk.eyJ1IjoidHdlbmVib2FoIiwiYSI6ImNqc3JqcXp1aTFqZ3I0NHN6eWx1emJxYTEifQ.WsB6CDI8nv3ge21eTNYv-A';
request({url:geocode, json:true}, (error, response) => {
  if(error) {
    callback('Unable to connect to location services!', undefined);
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

geocode('kumasi ghana', (error, data) => {
    
     console.log('Problem', error);
     console.log('Data', data);
})

```
