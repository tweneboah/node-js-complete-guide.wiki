# dev-blog-v16-Attaching a user's name to post he/she created

* Our main goal is to attach the username who is creating the post to the post he/she is creating
* To do this we have to save the user who is creating the post to the post he/she is creating
* The idea is that we want to attach a user's name to post he/she created
* For this to work we have to authenticate the user 

## How to associate a login user details to a post he/she is creating

* First we have to create a field in our post model and this fields are what we will save the login user details when creating the post

* With this concept we can save any data from elsewhere other than data coming from a form. We can make an http request to some external data and save it into our database. The concept is the same.

## 2. Modifying the Post model to save the login user's detail

```js
const mongoose = require('mongoose');

const postSchema = new mongoose.Schema({
    title: String,
    description: String,
    comments: [
        {
            type: mongoose.Schema.Types.ObjectId,
            ref: 'Comment'
        }
    ],
    //embeding the login user who is creating this post

    //It's recommended to save the id of the logged in user as mongoDB ObjectId

    author: {
        id: {
            type: mongoose.Schema.Types.ObjectId,
            ref: 'User'
        },
        username: String
    }
   
});

module.exports = mongoose.model('Post', postSchema);
```
## 3. Route to get the post creation form
```js
//1.GET the form
router.get('/posts/new', middleware.isLogin, (req, res) => {
    console.log('AUTH USER', req.user)
    res.render('posts/createPost')
})

```

## 4. Route for saving the user's login details to the post he/she is creating

```js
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

```

## 5. Fetching all post with the user who created it

* At this we have addition field to our post model which is the user so anytime we fetch all post or a single post there is user property attached to it so we can display one the screen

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