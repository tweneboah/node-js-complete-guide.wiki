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

# Creating and sending an event with data from the backend server to client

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

# Client triggering event  to cause changes to the backend server for every connected user get the updated data at realtime

# 1st : Create an event in the clientside

* This event will fire at the backend server whenever this button is clicked
* For this kind of event we won't send any data but the logic is that whenever this function get fired it
 it will cause a data to change in our backend server base on our logic to change the data at the backend

```js
document.querySelector("#increment").addEventListener("click", () => {
  console.log("click");
  socket.emit("increment");
});

```

# 2nd: Backend server receiving the event

```js
io.on("connection", (socket) => {
  console.log("New User has been connected ");

  socket.on("increment", () => {
    count = count + 1; 
  });
});

``` 
* The above code simply means that when the button is clicked in our clientside we should update the count
* At this stage are not we are not sending back the updated data to the client so let's do that

# 3rd: Sending back the updated data to the client

```js
io.on("connection", (socket) => {
  socket.on("increment", () => {
    count = count + 1;
    //Send back the update to display
    io.emit("greatUpdate", count);
  });
  console.log("counted", count);
});
```
* You could see that we use 
```js
io.emit("greatUpdate", count);
``
instead of 
```js
socket.emit("greatUpdate", count);
```

* The difference is that when use **socket.emit("greatUpdate", count);** the other connected user won't get the update at realtime because socket means the current connected user

* To update all connected user use **io.emit("greatUpdate", count);**

# 4th: Client receiving the updated data

```js
socket.on("greatUpdate", (update) => {
  console.log("YEAH UPDATE FROM THE SERVER", update);
});
```

# DEMO APP: Complete chat simple app

# . Server Code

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

io.on("connection", (socket) => {
  console.log("New User just joined");
  //send message
  socket.emit("message", "Welcome Buddy");
  //receive message
  socket.on("sendMessage", (message) => {
    console.log(message);
    //send back the message to all users
    io.emit("SendingBackReceivedMessage", message);
  });
});

server.listen(port, () => {
  console.log(`Server is up on port ${port}!`);
});

```

# 2. Client code

```js

const socket = io();

//Receiving the welcome message
socket.on("message", (message) => {
  console.log(message);
});

document.querySelector("#message-form").addEventListener("submit", (e) => {
  e.preventDefault();

  const message = e.target.elements.message.value;

  socket.emit("sendMessage", message);
});

//Receiving the message sent to the server
socket.on("SendingBackReceivedMessage", (message) => {
  console.log(message);
});

```

# Broadcasting
================

* There is we alert all users when there is a new connection and alert all users when a user leaves the chat room

* When we broadcast we send message to all user except the current client

# When a new user joins and leave - Backend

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

io.on("connection", (socket) => {
  console.log("New User just joined");
  //send message
  socket.emit("message", "Welcome Buddy");
  //receive message

  //Broadcasting
  //This send message to all connected user except the current user

  //When a user joins
  socket.broadcast.emit("broadCastMessage", "A new user has joined");

  //When a user leaves
  socket.on("disconnect", () => {
    io.emit("logoutMessage", "A user has left");
  });

  socket.on("sendMessage", (message) => {
    console.log(message);
    //send back the message to all users
    io.emit("SendingBackReceivedMessage", message);
  });
});

server.listen(port, () => {
  console.log(`Server is up on port ${port}!`);
});

```

## When a new user joins and leave - client 
```js
const socket = io();

//Receiving the welcome message
socket.on("message", (message) => {
  console.log(message);
});

document.querySelector("#message-form").addEventListener("submit", (e) => {
  e.preventDefault();

  const message = e.target.elements.message.value;

  socket.emit("sendMessage", message);
});

//Receiving a broadcast message when a user joins
socket.on("broadCastMessage", (message) => {
  console.log(message);
});

//Receiving message when a user logout
socket.on("logoutMessage", (message) => {
  console.log(message);
});
//Receiving the message sent to the server
socket.on("SendingBackReceivedMessage", (message) => {
  console.log(message);
});

```

# Getting current connected user Location -Backend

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

io.on("connection", (socket) => {
  console.log("New User just joined");
  //send message
  socket.emit("message", "Welcome Buddy");
  //receive message

  //Broadcasting
  //This send message to all connected user except the current user

  //When a user joins
  socket.broadcast.emit("broadCastMessage", "A new user has joined");

  //When a user leaves
  socket.on("disconnect", () => {
    io.emit("logoutMessage", "A user has left");
  });

  socket.on("sendMessage", (message) => {
    console.log(message);
    //send back the message to all users
    io.emit("SendingBackReceivedMessage", message);
  });

  //Receiving user geolocation
  socket.on("sendLocation", (coords) => {
    //Send back the location to all users
    io.emit(
      "locationShared",
      `https://google.com/maps?q=${coords.latitude},${coords.longitude}`
    );
  });
});

server.listen(port, () => {
  console.log(`Server is up on port ${port}!`);
});


```

# Getting currently connected user Location - Client

```js

const socket = io();

//Receiving the welcome message
socket.on("message", (message) => {
  console.log(message);
});

document.querySelector("#message-form").addEventListener("submit", (e) => {
  e.preventDefault();

  const message = e.target.elements.message.value;

  socket.emit("sendMessage", message);
});

//Receiving a broadcast message when a user joins
socket.on("broadCastMessage", (message) => {
  console.log(message);
});

//Receiving message when a user logout
socket.on("logoutMessage", (message) => {
  console.log(message);
});
//Receiving the message sent to the server
socket.on("SendingBackReceivedMessage", (message) => {
  console.log(message);
});

//GET LOCATION
document.querySelector("#send-location").addEventListener("click", () => {
  if (!navigator.geolocation) {
    return alert("Geolocation is not supported by your browser.");
  }

  navigator.geolocation.getCurrentPosition((position) => {
    socket.emit("sendLocation", {
      latitude: position.coords.latitude,
      longitude: position.coords.longitude,
    });
  });
});

//Receiving users location
socket.on("locationShared", (location) => {
  console.log("This is my location", location);
});

```


# Event Acknowledgement

* This is when a user get notified when his message was delivered to server successfully

* In our use case it's a client sending message and the server will send a message back to the user that
 the message was delivered successfully
* So what we will do is we will pass the third argument to emit event as a callback function

* You can also use this function for validation example avoid bad words
## Client code

```js
document.querySelector("#message-form").addEventListener("submit", (e) => {
  e.preventDefault();

  const message = e.target.elements.message.value;

  //We want to get notified by our server that our message was delivered successfully
  // so we will pass a function as a second arg
  socket.emit("sendMessage", message, () => {
    console.log("The message was delivered");
  });
});

```



## Backend

```js
  //Since we pass acknowledgement function to this event from the client which is a function so we will receive it here and call it
  socket.on("sendMessage", (message, callbackForAcknowledgement) => {
    console.log(message);
    //send back the message to all users
    io.emit("SendingBackReceivedMessage", message);

    callbackForAcknowledgement();
  });

```