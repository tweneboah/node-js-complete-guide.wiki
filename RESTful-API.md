```javascript
const express = require('express');
require('/db/mongoose');
const User = require('./models/user')

const app = express();
const port = process.env.PORT || 3000

app.use(express.json())
app.post('/users', (req, res)=>{
    console.log(req.body)
  res.send('Testing')
})

app.listen(port, () => {
    console.log('Server is runing on port ' + port)
})
```