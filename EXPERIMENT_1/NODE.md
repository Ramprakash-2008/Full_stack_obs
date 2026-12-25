# Node.js Installation and Configuration (Windows)

## 1. What is Node.js?

Node.js lets you run JavaScript outside a web browser. It is commonly
used to build backend applications and run development tools.

## 2. Requirements

-   Windows 10 or Windows 11
-   Internet connection
-   Administrator permission may be needed to install software

## 3. Install Node.js

1.  Open the official website: https://nodejs.org/
2.  Download the **LTS** version for Windows.
3.  Run the downloaded installer.
4.  Keep the recommended options enabled, including adding Node.js to
    `PATH`.
5.  Finish the installation.

## 4. Verify the installation

Open Command Prompt or PowerShell and run:

``` bash
node -v
npm -v
```

Both commands should display version numbers. `npm` is the Node Package
Manager and is installed with Node.js.

## 5. Create and run a test project

``` bash
mkdir node-demo
cd node-demo
npm init -y
```

Create a file named `app.js` containing:

``` javascript
console.log("Node.js is working!");
```

Run it:

``` bash
node app.js
```

Expected output:

``` text
Node.js is working!
```

## 6. Useful commands

  Command                        Purpose
  ------------------------------ ---------------------------------
  `node -v`                      Check Node.js version
  `npm -v`                       Check npm version
  `npm init -y`                  Create a default `package.json`
  `npm install package-name`     Install a project dependency
  `npm uninstall package-name`   Remove a dependency

## 7. Troubleshooting

-   If `node` or `npm` is not recognized, close and reopen the terminal.
-   If the issue continues, check that the Node.js installation folder
    is included in the Windows `PATH`.
-   Download Node.js only from the official website.

**Result:** Node.js and npm are installed and a basic JavaScript program
runs successfully.
