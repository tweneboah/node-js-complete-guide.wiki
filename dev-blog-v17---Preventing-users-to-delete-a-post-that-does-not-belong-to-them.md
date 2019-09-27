# Authorisation

# dev-blog-v17 - Preventing users to delete a post that does not belong to them

# Preventing a user to edit/delete which does not belong to them

* First you will check if a user is authenticated
* If authenticated, then we will check if the user owns that post/comment. This is how we will check:
* We will compare the ```id``` of the user on the post and the ```id``` of the logged in user. If it matches then that user owns that post/comment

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

```javascript
if(foundPost.author.id.equals(req.user.id)){
     //If authenticated, does this user owns this post?
       res.render('posts/editPost.ejs', {post: foundPost})
        }else {
            //If no return him back from where he is coming from
                    res.send(`<h1>This post does not belong to you</h1>`)
       }
```