# Express.js Installation and Configuration (Windows)

## 1. What is Express.js?

Express.js is a web framework for Node.js. It makes it easier to create
backend servers, APIs and routes.

## 2. Requirements

-   Node.js and npm installed
-   Command Prompt or PowerShell
-   Internet connection

Check Node.js and npm:

``` bash
node -v
npm -v
```

## 3. Create a project

``` bash
mkdir express-demo
cd express-demo
npm init -y
```

## 4. Install Express

``` bash
npm install express
```

## 5. Create the server

Create a file named `server.js`:

``` javascript
const express = require("express");

const app = express();
const PORT = 3000;

app.get("/", (req, res) => {
  res.send("Hello from Express.js!");
});

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});
```

## 6. Run the server

``` bash
node server.js
```

Open this address in your browser:

http://localhost:3000

You should see:

``` text
Hello from Express.js!
```

Stop the server by pressing `Ctrl + C` in the terminal.

## 7. Useful commands

  Command                 Purpose
  ----------------------- -------------------------------------
  `npm init -y`           Create `package.json`
  `npm install express`   Install Express
  `node server.js`        Start the server
  `npm list express`      Check the installed Express package

## 8. Troubleshooting

-   Make sure Node.js is installed before installing Express.
-   Run commands from the folder that contains `package.json`.
-   If port 3000 is already in use, change the `PORT` value in
    `server.js`.

**Result:** Express.js is installed and a simple backend server is
running.
