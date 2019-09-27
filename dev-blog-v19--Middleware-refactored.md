## dev-blog-v19 -Middleware refactored

## 1. The post edit route

```js
//EDIT POST

//1. Create the edit form

//2. Get the edit form and pass the post you want to edit to this form

router.get('/posts/update/:id/new', middleware.checkPostOwnership,  (req, res) => {

     //Check if the user is authenicated
    
        Post.findById(req.params.id, (err, foundPost) => {
            if(err){
                console.log(err)
            }else {
                res.render('posts/editPost.ejs', {post: foundPost})
            }
        })

});

```

## 2. The middleware

```js
middlewareObj.checkPostOwnership =   (req, res, next) => {
     //Check if the user is authenicated
     if(req.isAuthenticated()) {
        Post.findById(req.params.id, (err, foundPost) => {
            if(err){
                //If there is error redirect back
                res.redirect('back')
            }else {
         //If authenticated, does this user owns this post?. We can make the middleware to render edit always but it's advisable to move to the next in our code
            if(foundPost.author.id.equals(req.user._id)){
                // res.render('posts/editPost.ejs', {post: foundPost})
                next();
              }else {
         //If no return him back from where he is coming from
                res.redirect('back')
              }
            }
        })
    }else {
        //If not authenticated then redirect back to where the user was coming from
        res.redirect('back')
    }
}

```
