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