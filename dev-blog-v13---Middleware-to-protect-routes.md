# dev-blog-v13 - Middleware to protect routes

* This is a simple middleware to allow a user to login before creating a post.

## 1. Creating the middleware

* Create a separate folder call middleware and create the middleware function
* Pass this middleware as second argument

## Creating the middleware
* ``` req.isAuthenticated())``` was created by passport
* Middleware are always executed when a user request something

```js
const middlewareObj = {}

middlewareObj.isLogin = (req, res, next) => {
    if(req.isAuthenticated()){
        return next()
    }else {
        res.redirect('/users/login/new')
    }
    
}

module.exports = middlewareObj
```

## 2. pass this middleware to protect a route

```js
const express = require('express');
const Post = require('../models/Post');
const User = require('../models/User');
const router = express.Router();
const middleware = require('../middleware/index');



//CREATE POST

//1.GET the form
router.get('/posts/new', middleware.isLogin, (req, res) => {
    res.render('posts/createPost')
})


// CREATING POST LOGIC WITHOUT A USER

router.post('/posts', middleware.isLogin, (req, res) => {
     //Values from the form
      const title = req.body.title;
      const description = req.body.description;
      //build the values as object
      const newPost = {
          title: title,
          description: description
      };

      Post.create(newPost, (err, createdPost) => {
          if(err){
              console.log(err)
          }else {
              res.redirect('/posts');
          }
      })
})
```
