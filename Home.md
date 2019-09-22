# What is Node js?
This allows javascript to run on server

## How to create a server using Express JS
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

# Database Association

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

# Creating Post with Comments using real-life application- use dev-blog-v8 repo for reference