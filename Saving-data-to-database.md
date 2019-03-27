
### CREATING AND SAVING DATA TO DATABASE
### STEPS:
### 1.  Connect to database.
   i. This accept the url of the database and the name of your database you want to create (contact-manager)

```javascript
const mongoose = require('mongoose')
mongoose.connect('mongodb://127.0.0.1:27017/contact-manager', {
    useNewUrlParser: true, 
    useCreateIndex: true, 
    useFindAndModify: false
});
```
### 2.  Create the user model
1. This accept the name of your collection/table (User)and the properties you want to define

```javascript
const User = mongoose.model('User', {
    name: {
        type: String
    }, 
    age: {
        type: Number
    }
})
```
### 3. Create instance of the model/ Creating the real object
1. First create and instance of the model and this accept the properties you want to asign

2. After creating the instance we can do all sorts of operation on the object, example, saving, updating or deleting the object

```javascript
const tweneboah = new User({
    name: 'Emmanuel',
    age: 30
})
```
### 4. Saving to database
1. Saving the data to database

2. This return a promise a promise
```javascript
tweneboah.save().then((data)=> {
   console.log(data)
}).catch((error) => {
   console.log('Error', error)
})
```
After this run this file and check your database and you will see that it has been created.
