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
the file we connect the client to WebSocket like this **io()**

## Determining if actually the client-side is connected to our server from the backend

* To achieve this in our backend server code this

```js
io.on("connection", () => {
  console.log("New websocket ");
});

```
* It takes 2 arguments thus event type and our code to run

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

//Remember this is a backend server

io.on("connection", () => {
  console.log("New websocket ");
});

server.listen(port, () => {
  console.log(`Server is up on port ${port}!`);
});

```

# How Socket.io works
=====================
* We have two servers
1. The clientside
2. Backend

## 1.  Connect socket.io to listen for a new connection on the backend server.

```js
io.on("connection", (socket) => {
  console.log("New User has been connected ");
  //Send data back to the client
  //This accept an event, but we will create our own event and pass in the name
  socket.emit("countUpdated");
});

```
* The purpose of this function, it will run as soon as there is a new connection. If we have 1000 connections it will run 1000 times

* This function takes 2 arguments
i. Event type thus 'connection'
ii. an argument thus 'socket' and this represent the information of the newly connected user

## 2. Configure the clientside server to receive events from the backend
* Because we load the clientside library we have access to the function to run as **io()** , this is how we connect the clientside.

# Creating and Receiving events and data from client to server and server to client

## Creating event from the server

```js
io.on("connection", (socket) => {
  console.log("New User has been connected ");

  //Send data back to the client
  //This accept an event, but we will create our own event and pass in the name
  socket.emit("countUpdated");
});

```
* The second arguments gives us access to a lot of functions we can communicate back to the connected user
## Creating custom event

* The name of the event can be anything

```js
socket.emit("countUpdated");
```
# Client receiving the event

```js
//Receiving event from server

io(); //This is how we called the client-server because of
// the clientside library we installed and this is a way of listening to an event from the server

const socket = io();
//The return value from this has namy functions we can emit data to the server

//RECEIVE THE EVENT FROM THE SERVER

//It takes the event we described in our server

socket.on("countUpdated", () => {
  console.log("The count has updated"); // This will appear in our console
});
```
* When we receive this event we can send any information to the user or send an event back to the server

# Creating and sending an event with data from backend server to client

* Our aim is to send a count value to the client

```js
let count = 0;
io.on("connection", (socket) => {
  console.log("New User has been connected ");
  socket.emit("countUpdated", count);
});

```
* We pass the value as a second argument to the emit function

# Client receiving the event with the data from the backend server

```js
io();
const socket = io();
socket.on("countUpdated", (dataFromBackendEvent) => {
  console.log("data from the server event", dataFromBackendEvent);
  console.log("The count has updated"); // This will appear in our console
});
```
