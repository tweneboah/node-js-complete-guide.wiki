# connecting to mongodb and insert into db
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
   db.collection('users').insertOne({
     name: 'Emmanuel',
     age: 30
   })
   
   console.log('Connected correctly')
})

```