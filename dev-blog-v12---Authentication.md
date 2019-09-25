# dev-blog-v12 - Authentication.

## Things needed

* passport
* passport-local
* passport-local-mongoose
* express-session

## Creating a model

* This is a model that will store the user and register the user
* NOTE: For the registeration we need **username** and **password** and this will be created by **passport-local-mongoose**
* Before this will work we have to plugin the passport-local-mongoose into the userSchema 
```js
userSchema.plugin(PassportLocalMongoose);
```
```js
const mongoose = require('mongoose');
const PassportLocalMongoose = require('passport-local-mongoose');

const userSchema = new mongoose.Schema({
    //Passport will create username and passport field automaticallly for us
    password: String,
    email: String,
    firstname: String,
    posts: [
        {
            type: mongoose.Schema.Types.ObjectId,
            ref: 'Post'
        }
    ] 
});

userSchema.plugin(PassportLocalMongoose);

module.exports = mongoose.model('User', userSchema);

```