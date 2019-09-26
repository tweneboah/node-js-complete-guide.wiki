# dev-blog-v12 - Authentication.

## Things needed

* passport
* passport-local
* passport-local-mongoose
* express-session

## 1. Creating a model

* This is a model that will store the user and register the user
* NOTE: For the registeration we need **username** and **password** and this will be created by **passport-local-mongoose**
* Before this will work we have to plugin the passport-local-mongoose into the userSchema 
* If we want to add more details about the user, we can do that
```js
userSchema.plugin(PassportLocalMongoose);
```
```js
const mongoose = require('mongoose');
const PassportLocalMongoose = require('passport-local-mongoose');

const userSchema = new mongoose.Schema({
   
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
## 2. Create a registration form

```js
<% include ../partials/header %> 


<link rel="stylesheet" href="/css/createPostForm.css">

 <div class="main bgImage">
        <section class="signup">
            <!-- <img src="images/signup-bg.jpg" alt=""> -->
            <div class="container">
                <div class="signup-content">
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
                            <span toggle="#password" class="zmdi zmdi-eye field-icon toggle-password"></span>
                        </div>

                         <div class="form-group">
                            <input type="submit" name="submit" id="submit" class="form-submit" value="Register"/>
                        </div> 
                        
                    </form>
                   
                </div>
            </div>
        </section>

    </div>


<% include ../partials/footer %> 

```

## 3. Create a route to render the form

### NOTE: Any route that has not a dynamic url thus with id example  ```/post/:id``` that route don't need to find anything and return it to the templates it's rendering

```js
//1. Get the form
router.get('/users/register/new', (req, res) => {
    res.render('users/register.ejs')
});

```

## 4. Registration Route

* When registering a user we don't pass the password field to the create function but rather we pass it as a second argument because we don't want to save the user's password in our database

```js

router.post('/users', (req, res) => {
    //let newUser = new User({username: req.body.username});
    //eval(require('locus'))
    //req.body contains all the data from the form. We can save the password in our DB incase someone loose his 
     password we can check since we don't have password reset features
  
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
           // return res.render('register')
        }else {
          console.log(user)
            passport.authenticate('local')(req, res, () =>{
               res.redirect('/posts')
            });
        }
    })
  })

```
# LOGIN

## 1. Create a login form

```js
<% include ../partials/header %> 


<link rel="stylesheet" href="/css/createPostForm.css">

 <div class="main bgImage">
        <section class="signup">
            <!-- <img src="images/signup-bg.jpg" alt=""> -->
            <div class="container">
                <div class="signup-content">
                    <form action='/users/login' method='POST' id="signup-form" class="signup-form">
                        <h2 class="form-title">Login</h2>

                        <div class="form-group">
                            <input type="text" class="form-input" name="username" id="name" placeholder="Username"/>
                        </div>

                        <div class="form-group">
                            <input type="text" class="form-input" name="password" id="name" placeholder="Password"/>
                        </div>
                        

                         <div class="form-group">
                            <input type="submit" name="submit" id="submit" class="form-submit" value="Login"/>
                        </div> 
                        
                    </form>
                   
                </div>
            </div>
        </section>

    </div>


<% include ../partials/footer %> 

```

## 2. Route to get the login form

```js
router.get('/users/login/new', (req, res) => {
 
    res.render('users/login.ejs')
   
  })
```

## 3. Login Logic

```js
  router.post('/users/login',passport.authenticate('local', {
    successRedirect: '/posts',
    failureRedirect: '/'
  }) , (req, res) => {
    
  });
```

## 4. logout

```js
  
  router.get('/users/logout', (req, res) => {
    req.logout();
    res.redirect('/')
  })

```