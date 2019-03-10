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