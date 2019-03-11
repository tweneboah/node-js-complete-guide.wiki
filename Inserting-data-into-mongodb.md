```javascript
const mongodb = require('mongodb');
const MongoClient = mongodb.MongoClient

//connecting
const connectionURL = 'mongodb://127.0.0.1:27017'
const databaseName = 'task-manager';

MongoClient.connect(connectionURL, {useNewUrlParser: true}, (error, client) => {
   if(error) {
     return  console.log('Unable to connect to database')
   }
   //inserting data into db
   const db = client.db(databaseName)

    db.collection('task').insertMany([{
      description: 'Learning node js',
      completed: false
    },{
      description: 'Going to teach',
      completed: true
    }
    ], (error, results) => {
      if(error){
        return console.log('Unable to insert data')
      }
      console.log(results.ops)
    })

})
```


***
# All codes
```javascript
//CRUD
const mongodb = require('mongodb');
const MongoClient = mongodb.MongoClient

//connecting
const connectionURL = 'mongodb://127.0.0.1:27017'
const databaseName = 'task-manager';

MongoClient.connect(connectionURL, {useNewUrlParser: true}, (error, client) => {
   if(error) {
     return  console.log('Unable to connect to database')
   }
   //inserting data into db
   const db = client.db(databaseName)
  //  db.collection('users').insertOne({
  //    name: 'Emmanuel',
  //    age: 30
  //  }, (error, results) => {
  //    if(error) {
  //      return console.log('Unable to insert user')
  //    }
  //    console.log(results.ops);
  //  })

  // db.collection('users').insertMany([
  //   {
  //     name:'Emmanuel',
  //     age: 30
  //   }, {
  //     name: 'Tweneboah',
  //     age: 29
  //   }
  // ], (error, results)=>{
  //     if(error) {
  //       return console.log('Unable to insert data')
  //     }
  //     console.log(results.ops)
  // })



    db.collection('tasks').insertMany([{
      description: 'Learning node js',
      completed: false
    },{
      description: 'Going to teach',
      completed: true
    }
    ], (error, results) => {
      if(error){
        return console.log('Unable to insert data')
      }
      console.log(results.ops)
    })

})
```