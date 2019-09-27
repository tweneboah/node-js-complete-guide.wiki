# Authorisation

# dev-blog-v17 - Preventing users to delete a post that does not belong to them

# Preventing a user to edit/delete which does not belong to them

* First you will check if a user is authenticated
* If authenticated, then we will check if the user owns that post/comment. This is how we will check:
* We will compare the ```id``` of the user on the post and the ```id``` of the logged in user. If it matches then that user owns that post/comment
* Our main target is to hide the edit form from the user who is not the owner of the post


## Checking if a user is authenticated

```javascript
   if(req.isAuthenticated()){
   
    }else {
       
}

```

## Comparing the the id on the post/comment and the id of the current logged in user if it matches

* You may think we can do something like this, but this will always gives you false because the user's id we saved in mongodb are of type object whilst the id of the currnent logged in user from passport is a string so this will always gives a false

```javascript
if(foundPost.author.id === req.user.id){

}

```
* To avoid this mongoose has given us an API called ```equals()```
* ```(foundPost.author.id.equals(req.user.id))``` . This will check if the user id found on the post is equals to the current logged in user ID

```javascript
if(foundPost.author.id.equals(req.user.id)){
     //If authenticated, does this user owns this post?
       res.render('posts/editPost.ejs', {post: foundPost})
        }else {
            //If no return him back from where he is coming from
                    res.send(`<h1>This post does not belong to you</h1>`)
       }
```

## Complete code

```js
const express = require('express');
const Post = require('../models/Post');
const router = express.Router();
const middleware = require('../middleware/index');



//CREATE POST

//1.GET the form
router.get('/posts/new', middleware.isLogin, (req, res) => {
    console.log('AUTH USER', req.user)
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
          
        //Attach the created post to the login user
        createdPost.author.id = req.user.id;
        createdPost.author.username = req.user.username;
        createdPost.save();

        console.log('I CREATED THIS', createdPost);
          if(err){
              console.log(err)
          }else {
              res.redirect('/posts');
          }
      })
})

//FETCHINF ALL POSTS
router.get('/posts', (req, res) => {
    Post.find({}, (err, allPosts) => {
        if(err){
            console.log(err)
        }else{
            res.render('posts/posts.ejs', {posts: allPosts})
        }
    })
});



//Show more route
//Remember that at this point there is a comment created for this so we have to populate this comment and display it

router.get('/posts/:id', (req, res) => {
    Post.findById(req.params.id).populate('comments').exec((err, postWithComments) => {
        if(err){
            console.log(err)
        }else{
            
            res.render('posts/show.ejs', {post: postWithComments, auth: req.user})
        }
    })
});



//DELETE
router.delete('/posts/:id', middleware.isLogin, (req, res) => {
    console.log('deleted')
    Post.findByIdAndRemove(req.params.id, (err, foundPost) => {
        if(err){
            console.log(err)
        }else {
             res.redirect('/posts')
        }
    })
});


//EDIT POST

//1. Create the edit form

//2. Get the edit form and pass the post you want to edit to this form

router.get('/posts/update/:id/new', middleware.isLogin,  (req, res) => {
    //Find the post and pass it to this template
    Post.findById(req.params.id, (err, foundPost) => {
        console.log('Found Post', foundPost.author)
        console.log('Auth', req.user)
        if(err){
            console.log(err)
        }else {

            if(req.isAuthenticated()) {
                //Check if the user is authenicated
                if(foundPost.author.id.equals(req.user.id)){
                //If authenticated, does this user owns this post?
                    res.render('posts/editPost.ejs', {post: foundPost})
                }else {
                    //If no return him back from where he is coming from
                    res.redirect('back')
                }
                 
            }else {
                res.send(`<h1>You are not authorised to do this!!</h1>`)
            }
           
        }
    })
});
//=================
//3.Update Logic
//=================

router.put('/posts/update/:id', (req, res) => {

     //find the post you want to update and then retrieve the data from the form you want to update. Because of that we will build the data coming from the edit form and pass it as a second arguemnt to findByIdAndUpdate,

           let postToBeUpdate = {
        title: req.body.title,
        description: req.body.description
    };
    //Find the post you want to update
      Post.findByIdAndUpdate(req.params.id, postToBeUpdate, (err, updatedPost) => {
          if(err){
              console.log(err)
          }else {
            //res.send(updatedPost);
            res.redirect(`/posts/${updatedPost.id}`)
          }
      })
})
module.exports = router;
```