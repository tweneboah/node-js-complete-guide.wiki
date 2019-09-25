# Project setup - use dev-blog-v1-repo

***

* Created the server with a route
* configured ejs /partials
* Connected to mongoDB


## Server withe route

```javascript
const express = require('express');
const app = express();

//ROUTES
app.get('/', (req, res) => {
    res.send('App')
})


//SERVER
const PORT = process.env.PORT || 3000
app.listen(PORT,() => {
    console.log(`The Server is running on port ${PORT}`)
});
```

## Connectected to MongoDb

```javascript
// DB CONNECTION
  const DB_URL = process.env.DATABASE_URL || 'mongodb://localhost/Dev-Blog'

  mongoose.connect( DB_URL, {
    useNewUrlParser: true,
    useCreateIndex: true,
    useFindAndModify: false,
    useUnifiedTopology:true
    })
    .then(() => console.log("DB Connected successfully.."));


```

## configured and EJS

* This is the bottom of the html page
* I installed jquery for bootstrap

## footer
```html
 <!-- Optional JavaScript -->
    <!-- jQuery first, then Popper.js, then Bootstrap JS -->
    <script src="https://code.jquery.com/jquery-3.3.1.slim.min.js" integrity="sha384-q8i/X+965DzO0rT7abK41JStQIAqVgRVzpbzo5smXKp4YfRvH+8abtTE1Pi6jizo" crossorigin="anonymous"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.14.7/umd/popper.min.js" integrity="sha384-UO2eT0CpHqdSJQ6hJty5KVphtPhzWj9WO1clHTMGa3JDZwrnQq4sF86dIHNDz0W1" crossorigin="anonymous"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/js/bootstrap.min.js" integrity="sha384-JjSmVgyd0p3pXB1rRibZUAYoIIy6OrQ6VrjIEaFf/nJGzIxFDsf4x0xIM+B07jRM" crossorigin="anonymous"></script>
  </body>
</body>
</html>
```

## header partial

* Bootstrap and custom css will be placed in the header like so
```html
<!DOCTYPE html>
<html lang="en">
<head>
 <meta charset="UTF-8">
 <meta name="viewport" content="width=device-width, initial-scale=1.0">
 <meta http-equiv="X-UA-Compatible" content="ie=edge">

 <!-- Bootstrap CSS -->
 <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css" integrity="sha384-ggOyR0iXCbMQv3Xipma34MD+dH/1fQ784/j6cY/iJTQUOhcWr7x9JvoRxT2MZw1T" crossorigin="anonymous">

 <title>Dev-Blog</title>
</head>
<body>

```

# Using dev-blog-v2
## Making a post Request

At this point we have to make a post request to server to save it into database
## Steps:
* Connect to mongoDb
* Create a model for the post
* Create a route that will get the form
* Create a route to make the post request logic
* Create a form to make the post request


## Connecting to mongoDB
```javascript
  const DB_URL = process.env.DATABASE_URL || 'mongodb://localhost/Dev-Blog'

  mongoose.connect( DB_URL, {
    useNewUrlParser: true,
    useCreateIndex: true,
    useFindAndModify: false,
    useUnifiedTopology:true
    })
    .then(() => console.log("DB Connected successfully.."));

```

## Post Model

```javascript
const mongoose = require('mongoose');

const postSchema = new mongoose.Schema({
    title: String,
    description: String
});

module.exports = mongoose.model('Post', postSchema);

```

## Get post request form

* _res.render_ will display the form
```javascript
app.get('/posts/new', (req, res) => {
    res.render('posts/createPost.ejs')
})

```

## Post Request Logic

* Before making a post request we need to know these
1. You have to configure express to accept data from a form by using a middleware call body-parser
2. The name attribute on the form is what express can use to grab the data from the form
3. Require the Post model

### Code demo

```javascript

const bodyParser = require('body-parser');
const mongoose = require('mongoose');
const Post = require('./models/Post');


 
//Configuring express to pass incoming request
app.use(bodyParser.urlencoded({extended: true}));


//POST LOGIC
app.post('/posts', (req, res) => {
    //Values from the form
    let title = req.body.title;
    let description = req.body.description;
    const newPost = {title: title, description: description};
    Post.create(newPost, (err, newlyCreatedPost) => {
        if(err){
            console.log(err)
        }else{
            res.send(newlyCreatedPost)
        }
    })

})

```

# Database Association - Use dev-blog-v6, v7 repo

This is the process of linking models/entities together, for example users and Posts.
Types of association

* One to many [Users and Post]
* Many to one
* Many to many [students and courses]

## Types of Database association in MongoDB

1. Embeded Association
2. Reference Method

# Embeded Method
* For embeded method let's say you want a user to create a more post, all what you will do is you define a property in the users model say posts and it's type wwill be an array where you will embed the postSchema in to it 
```javascript
const userSchema = new mongoose.Schema({
    name: String,
    email: String,
    posts: [postSchema]
});
```

## Steps
1. Create the models

## Post model
```javascript

const postSchema = new mongoose.Schema({
    title: String,
    text: String

});
const Post = mongoose.model('Post', postSchema);

```

## Users model
```javascript
const userSchema = new mongoose.Schema({
    name: String,
    email: String,
    posts: [postSchema]
});
const User = mongoose.model('User', userSchema);

```
* Before a user can create a post and associate the post to that particular user, we have to first create a user and then when creating the  post we will find that user and attach the post to that user

## Creating a sample
```javascript

const newUser = new User({
    email: "hermione@hogwarts.edu",
    name: "Hermione Granger"
});

//Saving the user
newUser.save();

```

## Creating a post and associate that post to the user

* First find the user either by ID, email or id

```javascript
User.findOne({email: "hermione@hogwarts.edu"}, function(err, foundUser){
    if(err){
        console.log(err);
    } else {
       console.log(foundUser)
    }
});
```
* This user we have found above represent a copy of our model.
* If you have a look at our model we have a property of post attach to it and that post property represent the post model `posts: [postSchema]`
* Because of that we can pull some property of the model like this `foundUser.posts`, this proprty must be defined in the user's model
* Next we can push any items into that object like this ``foundUser.posts.push({title: 'Node JS, text: 'complete nodejs'})``
* Next we have to save that user.

## Method 1: finding the user and then create the post

* For this style of creating notes posts for the user, the post we are creating won't get save into the post model but it will save into the user post array

```javascript

User.findOne({email:'atom'}, (err, user) => {
    if(err){
        console.log(err)
    }else{
       user.posts.push({
     //We can create field in our model and push any item into it
        title: "3 Things I really hate9999",
         text: "Voldemort.  Voldemort. Voldemort999"
        
       }, (err, data) => {
           if(err){
               console.log(err)
           }else{
            user.save((err, userWithPost) => {
                if(err){
                    console.log(err)
                }else {
                    userWithPost.save();
                    console.log(userWithPost)
                }
            })
           }
       })

    }
});

```

## Method 2: Create a post and then find a user.

* We will create the post, then we find the user and then we push the post created into the user founded at this post the post has already get save into it's original post and then we push the post into the user's post and then we re-save the user

```javascript
Post.create({
    title: "How to cook the best burger pt. 4BBBBB",
    text: "AKLSJDLAKSJDBBBBB"
  }, function(err, post){
      User.findOne({email: "atom"}, function(err, foundUser){
          if(err){
              console.log(err);
          } else {
              foundUser.posts.push(post);
              foundUser.save(function(err, data){
                  if(err){
                      console.log(err);
                  } else {
                      
                      console.log(data);
                  }
              });
          }
      });
  });
```

## Using a form, route to create a post and associate it to the user

```javascript
//POST LOGIC
app.post('/posts', (req, res) => {
    //Values from the form
      const title = req.body.title;
      const text = req.body.text;
      //build the values as object
      const newPost = {
          title: title,
          text: text
      } 
      //Create the post
      Post.create(newPost, (err, post) => {
          if(err){
              console.log(err)
          }else {
              User.findOne({email: '80@gmail.com'}, (err, user) => {
                  if(err){
                      console.log(err)
                  }else {
                      //Push post into this user's array
                      user.posts.push(post)
                      //Save it
                      user.save((err, userWithPost) => {
                          if(err){
                              console.log(err)
                          }else {
                              res.send(userWithPost)
                              console.log(userWithPost);
                          }
                      })
                  }
              })
          }
      })

    })

```
## fetching a user with it's post

```javascript
User.findOne({email: 'atom'}, (err, userWithPost) => {
    if(err){
        console.log(err)
    }else {
        console.log('User with Post', userWithPost)
    }
})

```


***

# Reference method

* The only difference between embed and reference is that embed store all the fields in to the user's post array while reference only store the ids.



* When fetching a user with it's post unless you use ``populate()`` which takes the field you want to attach to the user which in our case is the post and lastly you use ```excec()``` which takes a function to run to display the user with their post

## Post Model

```javascript
const postSchema = new mongoose.Schema({
    title: String,
    text: String

 });
```

## Uer Model

```javascript
const userSchema = new mongoose.Schema({
    name: String,
    email: String,
    posts: [
        {
            type: mongoose.Schema.Types.ObjectId,
            ref: 'Post'
        }
    ]
});
const User = mongoose.model('User', userSchema);
```
## creating a post which belong to that user

* First we will create a user and then we will search the user either by email and then we attach the post to that user

### Creating a user

```javascript
 //Creating a user
 const newUser = new User({
     email: "atom",
     name: "Emmanuel"
  });

newUser.save((err, user) => {
    console.log(user)
});

```

## Creating post and associate it to the user

```javascript

Post.create({
    title: 'Worked',
    text: 'WOOOOOW'
}, (err, postCreated) => {
    if(err){
        console.log(err)
    }else {
        //Find the user
        User.findOne({email: 'atom'}, (err, foundUser) => {
            if(err){
                console.log(err)
            }else{
                //Push the post into user's post array
                foundUser.posts.push(postCreated);
                //save the user and it will save the post
                foundUser.save((err, postCreatedWitUser) => {
                    if(err){
                        console.log(err)
                    }else {
                        console.log(postCreatedWitUser)
                    }
                })
            }
        })
    }
})
```

## fetching post for a particular user

```javascript

User.findOne({email: 'atom'}, (err, foundUser) => {
    if(err){
        console.log(err)
    }else {
        //The post here is what represent our post in the user's model
        foundUser.populate('posts').execPopulate((err, user) => {
            if(err){
                console.log(err)
            }else {
                console.log(user)
            }
        })
    }
});

```

## Using a form and Route to create a post and associate it this user

```javascript
//POST LOGIC
app.post('/posts', (req, res) => {
    //Values from the form
      const title = req.body.title;
      const text = req.body.text;
      //build the values as object
      const newPost = {
          title: title,
          text: text
      } 
      //Create the post
      Post.create(newPost, (err, post) => {
          if(err){
              console.log(err)
          }else {
              User.findOne({email: '80@gmail.com'}, (err, user) => {
                  if(err){
                      console.log(err)
                  }else {
                      //Push post into this user's array
                      user.posts.push(post)
                      //Save it
                      user.save((err, userWithPost) => {
                          if(err){
                              console.log(err)
                          }else {
                              res.send(userWithPost)
                              console.log(userWithPost);
                          }
                      })
                  }
              })
          }
      })

    })

```

## Fetching data for a particular with his/her posts

```javascript
 //Fetching Data for a particular user
app.get('/users/:id', (req, res) => {
    User.findById(req.params.id).populate('posts').exec((err, userWithPost) => {
        if(err){
            console.log(err)
        }else {
            res.send(userWithPost)
        }
    })
})
```

# Creating Post with Comments using real-life application- use dev-blog-v9 repo for reference.

## Steps:

* Embed the comments into post model using a reference metho like so
* Create a post route. Before that, you need a route to get the form
* Create the post logic.
* After creating the posts then it's time to create the comment, because we can now determined which post we need to create a comment
* We will create a route to display all the posts and there there will be a link to view more details about that post and there we can see another link to take use to the comment form
* Create a route to get the comment route. This will involve a nested route because we have to visit a particular post page and there we can access the comment route and then we can make a post request to that post



## Post model
```javascript
const mongoose = require('mongoose');

const postSchema = new mongoose.Schema({
    title: String,
    description: String,
    comments: [
        {
            type: mongoose.Schema.Types.ObjectId,
            ref: 'Comment'
        }
    ]
});

module.exports = mongoose.model('Post', postSchema);
```

## Comments model

```javascript
const mongoose  = require('mongoose');

const commentSchema = new mongoose.Schema({
    author: String, //This will refer to the authenticated user but now let's use a string
    text: String
});

module.exports = mongoose.model('Comment', commentSchema);
```

## Creating a post route

```javascript
router.post('/posts', (req, res) => {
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
              res.send(createdPost)
          }
      })
})
```

## Fetch all the post

```javascript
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
```

## Template to render all the post to the client

```javascript
<% include ../partials/header %> 

<link rel="stylesheet" href="/css/createPostForm.css">

<div>
    <h1>All Posts.</h1>

    <%posts.forEach((post) => {%>
        <h2><%=post.title%></h2>
        <p><%=post.description%></p>
        <a href="/posts/<%=post.id%>"> Read more</a>
   <% })%>

</div>

<% include ../partials/footer %> 
```

## Create a route to view more details about a single post

```javascript
//Show more details about a post Without comment


router.get('/posts/:id', (req, res) => {
    Post.findById(req.params.id, (err, foundpost) => {
        if(err){
            console.log(err)
        }else {
            res.render('posts/show.ejs', {post: foundpost})
        }
    })
});
```

***



# Creating a comment and attach to it's post

* Before that we have to visit the details page of the post we want to create a comment and there we can click on a link and it will take us to create a comment form

```javascript
<% include ../partials/header %> 


<link rel="stylesheet" href="/css/createPostForm.css">

<div>
    <h1>A Post</h1>
   
    <h2><%=post.title%></h2>
    <p><%=post.description%></p>   
   <h3>Comments</h3>
    <p><a class="btn btn-success" href="/posts/<%=post.id%>/comments/new">Add Comment</a></p>
    <%post.comments.forEach((post) => {%>
        <h5><%=post.author%></h5>
         <p><%=post.text%></p>
    <% })%>
</div>

<div>
   
</div>
<% include ../partials/footer %> 

```
## Get the create comment form route

```javascript
//1.GET the  comment form
router.get('/posts/:id/comments/new', (req, res) => {
    //We have to pass a single  post whose id is the url to this template so that we can get dynamuc access to individual post id
    Post.findById(req.params.id, (err, foundPost) => {
     
        if(err){
            console.log(err)
        }else {
            res.render('comments/createComment.ejs', {post: foundPost})
        }
    })
   
});

```

## Create the comment and attach to the post Logic

```javascript
//COMMENT LOGIC
router.post('/posts/:id/comments', (req, res) => {
    //Values from the form
      const author = req.body.author;
      const text = req.body.text;
      //build the values as object
      const newComment = {
          author: author,
          text: text
      } 
     //Create the comment and save it
     Comment.create(newComment, (err, cretedComment) => {
      //At this point the comment has been created and save
      //So next we have to take this comment and find the post in the url and attach this comment to it and resave the post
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

## Create a route to fetch a post with it's comments

```javascript
//Remember that at this point there is a comment created for this so we have to populate this comment and display it

router.get('/posts/:id', (req, res) => {
    Post.findById(req.params.id).populate('comments').exec((err, postWithComments) => {
        if(err){
            console.log(err)
        }else{
            
            res.render('posts/show.ejs', {post: postWithComments})
        }
    })
});

```

## Displaying a post with comments to the client

```javascript
//Remember that at this point there is a comment created for this so we have to populate this comment and display it

router.get('/posts/:id', (req, res) => {
    Post.findById(req.params.id).populate('comments').exec((err, postWithComments) => {
        if(err){
            console.log(err)
        }else{
            
            res.render('posts/show.ejs', {post: postWithComments})
        }
    })
});

```



***


# Making Delete Request

* Remember that not all client browswer support delete, put and patch request
* So to avoid this we will use npm package called method_override
* This will make the browser understand that we are making a post request

## How to make delete request

* Install method_override
* configure method_override
* Create a delete route
* create a form to handle delete request

## install method_override

```javascript
npm i method-override
```

## Configuring method_override
```javascript
const methodOverride = require('method-override');
app.use(methodOverride('_method'));

```

## Creating delete route

```javascript
router.delete('/posts/:id', (req, res) => {
    console.log('deleted')
    Post.findByIdAndRemove(req.params.id, (err, foundPost) => {
        if(err){
            console.log(err)
        }else {
             res.redirect('/posts')
        }
    })
})
```

## Creating a link to make a request to the delete route

```javascript
<form action="/posts/<%=post._id%>?_method=DELETE" method='POST'>
        <button>Delete</button>
    </form>
```

# Making Update Request use dev-blog-v11 repo

* Configure the browser to accept PUT request as we did above
* Create a separate route for the edit form. Here you need to add a value attribute to the form because this will contains the values you want to edit
* Create a route to get the form. Here we will find the post by ID and pass this post to the template to edit

## Creating a route, find the post and pass it to the template

```javascript

 <form action="/posts/update/<%=post._id%>?_method=PUT" method="POST">
                <div class="form-group">
                    <input class="form-control" type="text" name="title" value= '<%=post.title%>''>
                </div>
            
                <div class="form-group">
                    <input class="form-control" type="text" name="description" value="<%=post.description%>">
                </div>
                <div class="form-group">
                    <button class="btn btn-lg btn-primary btn-block">Submit!</button>
                </div>
    </form>
```

## Create a route and pass the post to this template

### Get the edit form
```javascript

//1. Create the edit form

//2. Get the edit form and pass the post you want to edit to this form

router.get('/posts/update/:id/new', (req, res) => {
    //Find the post and pass it to this template
    Post.findById(req.params.id, (err, foundPost) => {
        if(err){
            console.log(err)
        }else {
            res.render('posts/editPost.ejs', {post: foundPost})
        }
    })
});

```

## Update Post logic

```javascript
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
```

# Authentication - Use dev-blog-v12

* This is where we will protect certain route from unauthenticated users
* We will use passport-local-mongoose.
* When a user get registered

## Installation and configuration

* On the main file app.js

```javascript
const passport = require('passport');
const LocalStrategy = require('passport-local');

//Passport Configuration
app.use(require('express-session')({
    secret: 'Am an advance node developer',
    resave: false,
    saveUninitialized: false
}));
app.use(passport.initialize());
app.use(passport.session());
passport.use( new LocalStrategy(User.authenticate()));
passport.serializeUser(User.serializeUser());
passport.deserializeUser(User.deserializeUser());

```

## Register a user using passport
* Require passport-local-mongoose
* Plugin the user model with passport-local-mongoose
* Remember that passport will automatically create the username and password field for us



```javascript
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
## Create a registration form

```javascript
  <form action='/users' method='POST' id="signup-form" class="signup-form">
            <h2 class="form-title">Register</h2>

              <div class="form-group">
                  <input type="text" class="form-input" name="username" id="name" placeholder="Username"/>
               </div>

                <div class="form-group">
                   <input type="text" class="form-input" name="password" id="name" placeholder="Password"/>
                 </div>
                 <div class="form-group">
                   <input type="text" class="form-input" name="firstname" id="name" placeholder="Firstname"/>
                   </div>

                  <div class="form-group">
                  <input type="email" class="form-input" name="email" id="password" placeholder="Description"/>
                        </div>

                 <div class="form-group">
                     <input type="submit" name="submit" id="submit" class="form-submit" value="Register"/>
                    </div> 
                        
                    </form>
               ```

## Create a route to display the registration form

```javascript
//1. Get the form
router.get('/users/register/new', (req, res) => {
    res.render('users/register.ejs')
});

```

## Create the registration Logic

* Remember that when registering a user, we don't save their password into the database but we rather save the hash one

```javascript
router.post('/users', (req, res) => {
    //let newUser = new User({username: req.body.username});
    //eval(require('locus'))
    //req.body contains all the data from the form. We can save the password in our DB incase someone loose his password we can check since we don't have password reset features
  
 //This does not include password
  
    let firstname = req.body.firstname;
    let email = req.body.email;
    //These fields are from passport
    let username = req.body.username;
    let password = req.body.password

    //Build an object for these fields
    const newUser = {
        firstname: firstname,
        email: email,
        username: username,
       
    }
  
    //NOTE THE WHOLE OF newUser contains the user model
    User.register(newUser, password, (err, user) => {
      
      console.log('New user created', newUser)
        if(err){
            console.log('Registration Error', err.message);
            return res.render('/users/register/new')
        }else {
          console.log(user)
            passport.authenticate('local')(req, res, () =>{
               res.redirect('/posts')
            });
        }
    })
  })
```

# Login

## Get the login form

```javascript
//Login form
router.get('/users/login/new', (req, res) => {
    res.render('users/login.ejs')
  })

```
# Login logic

```javascript
  //Login logic
  router.post('/users/login',passport.authenticate('local', {
    successRedirect: '/posts',
    failureRedirect: '/'
  }) , (req, res) => {
    
  });
``` 

# Logout

```javascript
  //logout route
  
  router.get('/users/logout', (req, res) => {
    req.logout();
    res.redirect('/')
  })

```

# Protecting Routes using Middleware

* When a user get registered and login successfully, passport has given us a function to determine if a user has authenticated or not
```javascript
req.isAuthenticated()
```
*   ```app.use()``` is a channel to execute any middleware before rendering the actual routes
* When a user is registered and login successfully, then that user can found at any route as object  ```req.user```


# Creating middleware to protect routes

* Create a middleware folder and code this

```javascript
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
* We are pushing a method to this object and export it to make available to any routes

## Requiring and using the middleware

```javascript

const middleware = require('../middleware/index');

//1.GET the form
router.get('/posts/new', middleware.isLogin, (req, res) => {
    console.log('AUTH USER', req.user)
    res.render('posts/createPost')
})

```

# app.use()

* This Mounts a  middleware function or functions at the specified path: the middleware function is executed when the base of the requested path matches path.
* This means in the ```app.use('/posts', middleware function)``` any route that matches  the one in the ```app.use()``` that middleware function will run before the route get mounted. If you don't specify a route in the  ```app.use()``` it means it will match any route

# app.locals

* The app.locals object has properties that are local variables within the application.
*Once set, the value of app.locals properties persist throughout the life of the application, in contrast with res.locals properties that are valid only for the lifetime of the request.

# res.locals

* An object that contains response local variables scoped to the request, and therefore available only to the view(s) rendered during that request / response cycle (if any). Otherwise, this property is identical to app.locals.

* This property is useful for exposing request-level information such as the request path name, authenticated user, user settings, and so on.

* This means that we can use res.locals to pass authenticaticated user to our templates
* When we pass this user to res.local all our templates have access to this variable
* Before achieving this we have to pass this res.local as a middleware to ```app.use()

```javascript
app.use(function (req, res, next) {
  res.locals.authUser = req.user
  res.locals.authenticated = !req.user.anonymous
  next()
})
```


# How to hide and how some navbar links from authenticated user and unauthenticated user

* Remember that when a user is authenticated by passport that user is available in our route as ```req.user``` . Therefore we will pass this to ```res.locals```
* So we will assign a variable to req.user and pass it as a middleware like so

```javascript
app.use(function (req, res, next) {
  res.locals.authUser = req.user
  res.locals.authenticated = !req.user.anonymous
  next()
})
```
* This means in any of our templates we can display the user as ```authUser``` which holds ```req.user```

## Passing the authenticated to the templates

* Since we have passed ```authUser = req.user``` to ```res.locals``` we can access the login user as ```authUser```

## Hiding navLink if a user is authenticated or not

* Here we will do conditional rendering

```javascript

 <% if(!authUser){%>
    <ul>
        <li><a href="/posts/new"> Create Post</a></li>
        <li><a href="/posts/"> All Posts</a></li>
        <li><a href="/users/register/new"> Register</a></li>
        <li><a href="/users/login/new"> Login</a></li>
    </ul>
 <%}else {%>
    <ul>
        <li><a href="/posts/new"> Create Post</a></li>
        <li><a href="/posts/"> All Posts</a></li>
        <li><a href="/users/register/new"> Register</a></li>
        <li><a href="/users/logout"> Logout</a></li>
    </ul>
 <%}%>
```

# Authorisation - Use dev-blog-v15 repo

* This is different from Authentication. Authorization is giving a previllage to delete a post he/she owns, this means a post created by someone cannot be deleted by any other person

* To do this we will create a field in the post/comment model to save the user's detail and attach it to the comment he/she is creating, then when a user login we will compare the user's details attached to the post/comment and compare it to the current login user if they or not, if it matches then we will authorize the user to edit/delete/delete the post


# How to associate a login user details to a post/comment he/she is creating

* First we have to create a field in our comment model and this fields are what we will save the login user details when creating the comment

* With this concept we can save any data from elsewhere other than data coming from a form. We can make an http request to some external data and save it into our database. The concept is the same.


## Modifying the comment model to save the login user's detail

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

* You may think we can do something like this, but this will gives you null because the user's id we saved in mongodb are of type object whilst the id of the currnent logged in user is a string so this will always gives a false

```javascript
if(foundPost.author.id === req.user.id){

}

```
* To avoid this mongoose has given us an API

```javascript

```