# MongoDB Installation and Configuration (Windows)

## 1. What is MongoDB?

MongoDB is a NoSQL database. It stores data as flexible, JSON-like
documents instead of using rows and columns in the same way as a
relational database.

## 2. Requirements

-   Windows 10 or Windows 11
-   Internet connection
-   Administrator permission may be needed

## 3. Install MongoDB Community Server

1.  Visit the official MongoDB Community Server download page:
    https://www.mongodb.com/try/download/community
2.  Select **Windows** and the **MSI** package.
3.  Download and run the installer.
4.  Choose the **Complete** setup.
5.  When offered, select the option to install MongoDB as a Windows
    Service.
6.  Complete the installation.

## 4. Install MongoDB Compass (GUI)

1.  Visit https://www.mongodb.com/try/download/compass
2.  Download the Windows installer.
3.  Run the installer and finish setup.
4.  Open MongoDB Compass.

Compass is a graphical tool for viewing databases and documents.

## 5. Connect to the local database

In MongoDB Compass, enter this connection string:

``` text
mongodb://127.0.0.1:27017
```

Click **Connect**. This is the usual local connection address when
MongoDB is running with its default settings.

## 6. Create a sample database and collection

1.  In Compass, select **Create Database**.
2.  Enter database name: `collegeDB`
3.  Enter collection name: `students`
4.  Create the database.

You can add a sample document to the `students` collection:

``` json
{
  "name": "Arun",
  "department": "CSE",
  "year": 2
}
```

## 7. Optional: use MongoDB from Node.js

Inside a Node.js project folder, install the MongoDB driver:

``` bash
npm install mongodb
```

Example connection file named `connect.js`:

``` javascript
const { MongoClient } = require("mongodb");

const uri = "mongodb://127.0.0.1:27017";
const client = new MongoClient(uri);

async function main() {
  try {
    await client.connect();
    console.log("Connected to MongoDB!");

    const db = client.db("collegeDB");
    console.log("Database selected:", db.databaseName);
  } catch (error) {
    console.error("MongoDB connection failed:", error.message);
  } finally {
    await client.close();
  }
}

main();
```

Run it:

``` bash
node connect.js
```

## 8. Troubleshooting

-   If Compass cannot connect, confirm that the MongoDB Windows Service
    is running.
-   Check that the connection string is `mongodb://127.0.0.1:27017` if
    you used the default local configuration.
-   If port 27017 is already in use, check your MongoDB configuration.
-   Install MongoDB Community Server for the database service; Compass
    by itself is only the graphical client.

**Result:** MongoDB Community Server and Compass are installed, and
Compass can connect to the local database.
