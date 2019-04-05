# USING EMBEDED METHOD
```javascript

const mongoose = require('mongoose');

//CONNECTING TO DB
mongoose.connect('mongodb://127.0.0.1:27017/DataAssociation-DB', {
    useNewUrlParser: true, 
    useCreateIndex: true,//help us to quickly access our database
    useFindAndModify: false
  });


    //POST SCHEMA
    let postSchema = mongoose.Schema({
        title: String,
        content: String
    });
    //POST MODEL
    let Post = mongoose.model('Post', postSchema);


  //USER SCHEMA
  const userSchema = mongoose.Schema({
      email: String,
      name: String,
      posts: [postSchema]
  });

  //USER MODEL
  let User = mongoose.model('User', userSchema);


  //CREATING USER
  let newUser = new User ({
      email: 'emma@gmail.com',
      name: 'Tweneboah'
  });

  //ADDING POST TO THE USER
  newUser.posts.push({
       title: 'God is coming',
       content: 'Prepare to meet him'
  });

  //SAVE THE NEW USER

//   newUser.save((error, user) => {
//       if(error){
//           console.log(error)
//       }else {
//           console.log(user)
//       }
//   });

  //SEARCHING FOR THE USER
  User.findOne({name: 'Tweneboah'}, (error, foundedUser) => {
      if(error){
          console.log(error)
      }else {
          //Adding another post
          foundedUser.posts.push({
              title: 'Education',
              content:'How to elevate poverty in education'
          });
          //Saving the post
          foundedUser.save((error, user) => {
              if(error){
                console.log(error)
              }else{
                  console.log(user)
              }
          });
      }
  });

// //CREATING POST
// let newPost = new Post ({
//     title: 'The end Time',
//     content: 'How do you avoid the end time?'
// });

// newPost.save((error, post) => {
//     if(error){
//         console.log(error)
//     }{
//         console.log(post)
//     }
// })
```

# USING REFERENCING METHOD
```javascript


const mongoose = require('mongoose');

//CONNECTING TO DB
mongoose.connect('mongodb://127.0.0.1:27017/DataAssociation2-DB', {
    useNewUrlParser: true, 
    useCreateIndex: true,//help us to quickly access our database
    useFindAndModify: false
  });


    //POST SCHEMA
    let postSchema = mongoose.Schema({
        title: String,
        content: String
    });
    //POST MODEL
    let Post = mongoose.model('Post', postSchema);
 

  //USER SCHEMA
  const userSchema = mongoose.Schema({
      email: String,
      name: String,
      posts: [{
        type: mongoose.Schema.Types.ObjectId,
        ref: 'Post'
      }]
  });

  //USER MODEL
  let User = mongoose.model('User', userSchema);

  //CREATING A USER
  // User.create({
  //   email:'bob@gmail.com',
  //   name: 'Bob Joe'
  // })

  //ADDING POST TO THE USER
  // Post.create({
  //   title:'How to be a programmer part 2',
  //   content:'It needs dedication'
  // }, (error, post) => {
  //   console.log(post)
  // })

  // CREATING A POST WITH A USER

  //NOTES:
  //First we create a post and we use findone to find a user and if that user is found we push that data into that person array. Here only the post id are stored inside the person post

  // Post.create({
  //   title:'How to be a programmer part 4',
  //   content:'It needs dedication bbbbbbb'
  // }, (error, post) => {
  //     User.findOne({email:'bob@gmail.com'}, (error, foundUser)=> {
  //       if(error){
  //         console.log(error)
  //       }else {
  //         foundUser.posts.push(post)
  //         foundUser.save((error, data) => {
  //           if(error){
  //             console.log(error)
  //           }else {
  //             console.log(data)
  //           }
  //         })
  //       }
  //     })
  // })

  //FINDIND A USER WITH ALL HIS POST BUT ONLY THE ID

  //FIND  A USER
  //FIND ALL POSTS FOR THAT USER
//.populate('posts') fetches the post
  User.findOne({email:'bob@gmail.com'}).populate('posts').exec((error, user) => {
       if(error){
         console.log(error)
       }else {
         console.log(user)
       }
  })

```