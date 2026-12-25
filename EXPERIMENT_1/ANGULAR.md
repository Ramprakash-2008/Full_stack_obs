# Angular Installation and Configuration (Windows)

## 1. What is Angular?

Angular is a web application framework used to build dynamic frontend
applications. It uses TypeScript.

## 2. Requirements

-   Node.js LTS and npm installed
-   A code editor such as Visual Studio Code
-   Internet connection

Check Node.js and npm:

``` bash
node -v
npm -v
```

## 3. Install Angular CLI

Open Command Prompt or PowerShell and run:

``` bash
npm install -g @angular/cli
```

Verify the installation:

``` bash
ng version
```

## 4. Create an Angular project

``` bash
ng new angular-demo
```

Choose the options requested by the setup prompts. For a beginner
project, the suggested defaults are suitable.

Move into the project folder:

``` bash
cd angular-demo
```

## 5. Run the application

``` bash
ng serve --open
```

Angular starts a development server and opens the application in your
browser. If it does not open automatically, visit:

http://localhost:4200

Stop the server with `Ctrl + C`.

## 6. Useful commands

  Command                        Purpose
  ------------------------------ ------------------------------------------
  `ng version`                   Display Angular CLI and Angular versions
  `ng new project-name`          Create a new Angular project
  `ng serve`                     Run the development server
  `ng serve --open`              Run the server and open the browser
  `ng generate component name`   Generate a component

## 7. Troubleshooting

-   If `ng` is not recognized, close and reopen the terminal.
-   Check that npm's global package location is available in your
    Windows `PATH`.
-   If installation fails, confirm that Node.js and npm are working.

**Result:** Angular CLI is installed and an Angular development
application runs locally.
