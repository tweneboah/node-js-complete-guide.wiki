# dev-blog-v14 - Showing/hiding navlink if a user is logged in or not
 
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
