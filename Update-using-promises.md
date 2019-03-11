# Using updateOne() using $set

```javascript
//CRUD
// const mongodb = require('mongodb');
// const MongoClient = mongodb.MongoClient

//using destructure
const {MongoClient, ObjectID} = require('mongodb');

//connecting
const connectionURL = 'mongodb://127.0.0.1:27017'
const databaseName = 'task-manager';

MongoClient.connect(connectionURL, {useNewUrlParser: true}, (error, client) => {
   if(error) {
     return  console.log('Unable to connect to database')
   }
  
   const db = client.db(databaseName)

  //UPDATING USING PROMISE
  db.collection('users').updateOne({
  _id: new ObjectID('5c8481ab9da64307201e00e5')
  }, {
    $set: {
      name: 'Prince'
    }
  }).then((result) => {
    console.log(result)
  }).catch((error) => {
    console.log(error)
  })
});
```
# Update using $inc
1. This increases a value

```javascript
//CRUD
// const mongodb = require('mongodb');
// const MongoClient = mongodb.MongoClient

//using destructure
const {MongoClient, ObjectID} = require('mongodb');

//connecting
const connectionURL = 'mongodb://127.0.0.1:27017'
const databaseName = 'task-manager';

MongoClient.connect(connectionURL, {useNewUrlParser: true}, (error, client) => {
   if(error) {
     return  console.log('Unable to connect to database')
   }
  
   const db = client.db(databaseName)

  //UPDATING USING PROMISE
  db.collection('users').updateOne({
  _id: new ObjectID('5c8481ab9da64307201e00e5')
  }, {
    $inc: {
      age: 2
    }
  }).then((result) => {
    console.log(result)
  }).catch((error) => {
    console.log(error)
  })
});
```
# Update using UpdateMany()

```javascript
//CRUD
// const mongodb = require('mongodb');
// const MongoClient = mongodb.MongoClient

//using destructure
const {MongoClient, ObjectID} = require('mongodb');

//connecting
const connectionURL = 'mongodb://127.0.0.1:27017'
const databaseName = 'task-manager';

MongoClient.connect(connectionURL, {useNewUrlParser: true}, (error, client) => {
   if(error) {
     return  console.log('Unable to connect to database')
   }

  //using updateMany
  db.collection('tasks').updateMany({
    completed: false
  },{
    $set: {
      completed: true
    }
  }).then((results) => {
    console.log(results.modifiedCount)
  }).catch((error)=>{
    console.log(error)
  })
});
```