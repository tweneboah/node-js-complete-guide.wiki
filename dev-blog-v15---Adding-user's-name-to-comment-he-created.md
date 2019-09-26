#  Use dev-blog-v15 repo

* Our main goal is to attach the username who is creating the comment to the comment he/she is creating
* To do this we have to save the user who is creating the comment to the comment he/she is creating

## How to associate a login user details to a post/comment he/she is creating

* First we have to create a field in our comment model and this fields are what we will save the login user details when creating the comment

* With this concept we can save any data from elsewhere other than data coming from a form. We can make an http request to some external data and save it into our database. The concept is the same.


## Modifying the comment model to save the login user's detail

## OPTION 1 : Saving the id of the logged in user id into our database as a string

```js
//This is the logged in user infor we want to save into our database
 author: {
      id: String,
      username: String
    }
```
* This option is good for small applications but ideally this idea is not recommended instead we will save the id of the user as a mongoDB object id


## OPTION 2 : Saving the id of the logged in user id into our database as mongoDB ObjectID

* This is the most recommended method
```js
    author: {
      id: {
         type: mongoose.Schema.Types.ObjectId,
         ref: 'User'
      },
      username: String
    }
```

## Option 1 Complete code

```javascript
const mongoose  = require('mongoose');

const commentSchema = new mongoose.Schema({
    //We will save the user who has logged in username and id to this comment
    author: {
      id: String,
      username: String
    },
    text: String
});

module.exports = mongoose.model('Comment', commentSchema);
```

## Option 2: Complete code

```js
const mongoose  = require('mongoose');

const commentSchema = new mongoose.Schema({
    //We will save the user who has logged in username and id to this comment
    author: {
      id: {
         type: mongoose.Schema.Types.ObjectId,
         ref: 'User'
      },
      username: String
    },
    
    text: String
});

module.exports = mongoose.model('Comment', commentSchema);
```
## Route for saving the user's login details to the comment he/she is creating

```javascript
//COMMENT LOGIC
router.post('/posts/:id/comments', (req, res) => {
    //Values from the form
      //const author = req.body.author;
      const text = req.body.text;
      //build the values as object
      const newComment = {
          text: text
      } 

     //Create the comment and save it
     Comment.create(newComment, (err, cretedComment) => {
      //At this point the comment has been created and save
      //So next we have to take this comment and find the post in the url and attach this comment to it and resave the post

      //Adding the login user's details to this newly created comment
      cretedComment.author.username = req.user.username;
      cretedComment.author.id = req.user.id
      cretedComment.save();
      console.log(cretedComment)
         if(err){
             console.log(err)
         }else {
            Post.findById(req.params.id, (err, foundPost) => {
                
                if(err){
                    console.log(err)
                }else {
                    foundPost.comments.push(cretedComment);
                    //Resave the post so that the comment can be assigned to it
                    foundPost.save();
                  
                    //Redirect to the post
                    res.redirect(`/posts/${foundPost.id}`)
                }
            })
         }
     }) 
    })

```

## Displaying post with comments and the user who created the comment

* Remember that at this point the comment model has a user details who created the comment and we have save the user's details the comment he/she is creating so on our template we can display the comments with the user

```js
router.get('/posts/:id', (req, res) => {
    Post.findById(req.params.id).populate('comments').exec((err, postWithComments) => {
        if(err){
            console.log(err)
        }else{
            
            res.render('posts/show.ejs', {post: postWithComments, auth: req.user})
        }
    })
});
```

## Displaying posts, comments with the users info
* We will use the posts show more template


```js
<% include ../partials/header %> 


<link rel="stylesheet" href="/css/createPostForm.css">
<div>
    <h1>A Post</h1>
   
    <h2><%=post.title%></h2>
    <p><%=post.description%></p>   
   <h3>Comments</h3>
    <p><a class="btn btn-success" href="/posts/<%=post.id%>/comments/new">Add Comment</a></p>

    <form action="/posts/<%=post._id%>?_method=DELETE" method='POST'>
        <button class="btn btn-danger">Delete</button>
    </form>

    <div>
        <a href="/posts/update/<%=post.id%>/new">Edit</a>
    </div>
    <%post.comments.forEach((post) => {%>
        <h5><%=post.author.username%></h5>
         <p><%=post.text%></p>
    <% })%>
</div>

<div>
   
</div>
<% include ../partials/footer %> 
```