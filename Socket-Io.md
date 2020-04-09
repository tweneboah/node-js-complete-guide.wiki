* Is bidirectional
* The server stays connected always unlike normal http server which trigers when a user makes a request

# Setting up Socket io

* We have to set up express in a way that can use socket io server

## Express server

```js
const path = require('path')
const express = require('express')

const app = express()

const port = process.env.PORT || 3000
const publicDirectoryPath = path.join(__dirname, '../public')

app.use(express.static(publicDirectoryPath))

app.listen(port, () => {
    console.log(`Server is up on port ${port}!`)
})
```

## Configured to use Socket io

* This means we created a server outside express server library

```js

const path = require("path");
const http = require("http");
const express = require("express");

const app = express();
const server = http.createServer(app);

const port = process.env.PORT || 3000;
const publicDirectoryPath = path.join(__dirname, "../public");

app.use(express.static(publicDirectoryPath));

server.listen(port, () => {
  console.log(`Server is up on port ${port}!`);
});

```
# Configuring WebSocket to use our server

* It expects to pass in raw Http server from node js other than express

```js
const path = require("path");
const http = require("http");
const express = require("express");
const socketio = require("socket.io");

const app = express();
const server = http.createServer(app); 

const io = socketio(server); //It expect to pass in raw http server from node other than express

const port = process.env.PORT || 3000;
const publicDirectoryPath = path.join(__dirname, "../public");

app.use(express.static(publicDirectoryPath));

server.listen(port, () => {
  console.log(`Server is up on port ${port}!`);
});

```
# Configure html page thus the client to work with socket io

* Load the client side library of socket io

```html
<!DOCTYPE html>
<html>
  <head> </head>
  <body>
    Chat App

    <script src="/socket.io/socket.io.js"></script>
  </body>
</html>

```

* Create your own js file in the frontend to connect to the server

```js
<!DOCTYPE html>
<html>
  <head> </head>
  <body>
    Chat App

    <script src="/socket.io/socket.io.js"></script>

    <script src="/js/chat.js"></script>
  </body>
</html>

```

* Since we load the socket io file first our chat.js file has some functions from the socket io so in our 
file we connect the client to webosocket like this **io()**

## Determing if actually the client side is connected to our sever from the backend

* To achieve this in our backend sever code this

```js
io.on("connection", () => {
  console.log("New websocket ");
});

```
* It takes 2 argument thus event type and our code to run

```js
const path = require("path");
const http = require("http");
const express = require("express");
const socketio = require("socket.io");

const app = express();
const server = http.createServer(app);

const io = socketio(server); //It expect to pass in raw http server from node other than express

const port = process.env.PORT || 3000;
const publicDirectoryPath = path.join(__dirname, "../public");

app.use(express.static(publicDirectoryPath));

//Remember this is backend server

io.on("connection", () => {
  console.log("New websocket ");
});

server.listen(port, () => {
  console.log(`Server is up on port ${port}!`);
});

```

# Sockek.io Events
----------------------
## How to transfer data from server to client

