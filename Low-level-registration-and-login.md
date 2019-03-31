```javascript
//jshint esversion:6
const express = require('express');
const bodyParser = require('body-parser');
const mongoose = require('mongoose');
const ejs = require('ejs');

const app = express();

app.use(express.static('public'));
app.use(bodyParser.urlencoded({extended:true}))
app.set('view engine', 'ejs');


//CONNECTING TO DATABASE

mongoose.connect('mongodb://127.0.0.1:27017/users-DB', {
    useNewUrlParser: true, 
    useCreateIndex: true,//help us to quickly access our database
    useFindAndModify: false
  });

//USER SCHEMA
const userShema = mongoose.Schema({
    password: {
        type: String,
    },
    email: {
        type: String
    }
});

//MODEL
const User = mongoose.model('User', userShema);



app.get('/', (req, res) => {
    res.render('home');
})


app.get('/login', (req, res) => {
    res.render('login')
})

app.get('/register', (req, res) => {
    res.render('register')
})
app.post('/register', (req, res) => {
    //Creating a user
    const newUser = new User ({
        email: req.body.username,
        password: req.body.password
    })
   //Saving to the DB
   newUser.save ((err, saved) => {
       if(err) {
           console.log(err)
       }else {
           console.log(saved)
           res.render('secrets')
       }
   })
})

//Login ROUTE
app.post('/login', (req, res)=> {
    const username = req.body.username;
    const password = req.body.password;

    User.findOne({email:username}, (err, foundUser) => {
        if(err) {
            console.log(err)
        }else{
            if(foundUser){
                if(foundUser.password === password) {
                    res.render('secrets')
                }
            }
        }
    })
})

app.listen(3000, (req, res) => {
    console.log('The server is runnning on port 3000')
})
```