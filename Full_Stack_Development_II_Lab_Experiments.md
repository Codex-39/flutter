# Full Stack Development -- II

## Lab Experiments

This repository contains the **Aim, Description, Program, and Output**
for all 10 Full Stack Development--II lab experiments (20 programs).

------------------------------------------------------------------------

## Experiment 1: ExpressJS -- Routing, HTTP Methods, Middleware

### 1(a) Define routes, handle routes, route parameters, query parameters and URL building

**Aim:**\
To write a Node.js program using ExpressJS to define routes, handle
different routes, use route parameters and query parameters, and build
URLs.

**Description:** - Routing directs users to different pages based on the
requested URL. - Route parameters get values from the URL. - Query
parameters pass additional information through the URL. - URL building
creates URLs dynamically. - Express provides methods such as `app.get()`
and `app.post()` to handle routes.

**Program (`app.js`):**

``` javascript
const express = require('express');
const app = express();

// Normal route
app.get('/', (req, res) => {
    res.send("Welcome to ExpressJS");
});

// Route parameter
app.get('/user/:name', (req, res) => {
    res.send("User Name: " + req.params.name);
});

// Query parameter
app.get('/search', (req, res) => {
    res.send("Search: " + req.query.name);
});

// URL building
app.get('/url', (req, res) => {
    const url = '/user/John';
    res.send("Generated URL: " + url);
});

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

**Output:** - `http://localhost:3000/` → `Welcome to ExpressJS` -
`http://localhost:3000/user/Ravi` → `User Name: Ravi` -
`http://localhost:3000/search?name=Java` → `Search: Java` -
`http://localhost:3000/url` → `Generated URL: /user/John`

### 1(b) Demonstrate the working of middleware

**Aim:**\
To write a Node.js program to demonstrate the working of middleware in
ExpressJS.

**Description:**\
Middleware is a function that executes between the request and response.
It can log request details, check authentication, process data, or send
a response. The `next()` function passes control to the next middleware.

**Program (`app.js`):**

``` javascript
const express = require('express');
const app = express();

// Middleware
app.use((req, res, next) => {
    console.log("Middleware executed");
    console.log("Request URL: " + req.url);
    next();
});

// Route
app.get('/', (req, res) => {
    res.send("Welcome to Home Page");
});

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

**Output:**

Browser:

``` text
Welcome to Home Page
```

Terminal:

``` text
Middleware executed
Request URL: /
Server running on port 3000
```

------------------------------------------------------------------------

## Experiment 2: ExpressJS -- Templating, Form Data

### 2(a) Use a templating engine

**Aim:**\
To write a Node.js program using the EJS templating engine in ExpressJS.

**Description:**\
A templating engine generates dynamic HTML pages. EJS stands for
Embedded JavaScript Templates. It allows JavaScript expressions to be
included in HTML and is useful for displaying dynamic information such
as names, marks, and student details.

**Install:**

``` bash
npm install express ejs
```

**Program (`app.js`):**

``` javascript
const express = require('express');
const app = express();

app.set('view engine', 'ejs');

app.get('/', (req, res) => {
    res.render('home', {
        name: 'Ravi',
        course: 'Full Stack Development'
    });
});

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

Create a folder named `views` and add `home.ejs`:

``` html
<!DOCTYPE html>
<html>
<body>
    <h1>Welcome <%= name %></h1>
    <h2>Course: <%= course %></h2>
</body>
</html>
```

**Output:**

``` text
Welcome Ravi
Course: Full Stack Development
```

### 2(b) Work with form data

**Aim:**\
To write a Node.js program using ExpressJS to accept and process form
data.

**Description:**\
Form data is information entered by users in HTML forms. Express uses
`express.urlencoded()` middleware to read data submitted using the POST
method. The submitted data is available through `req.body`.

**Program (`app.js`):**

``` javascript
const express = require('express');
const app = express();

app.use(express.urlencoded({ extended: true }));

app.get('/', (req, res) => {
    res.send(`
        <form method="POST" action="/submit">
            Name: <input type="text" name="name">
            <button type="submit">Submit</button>
        </form>
    `);
});

app.post('/submit', (req, res) => {
    res.send("Welcome " + req.body.name);
});

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

**Output:**\
Enter `Ravi` in the form and click Submit.

``` text
Welcome Ravi
```

------------------------------------------------------------------------

## Experiment 3: ExpressJS -- Cookies, Sessions, Authentication

### 3(a) Session management using cookies and sessions

**Aim:**\
To write a Node.js program to demonstrate session management using
cookies and sessions in ExpressJS.

**Description:** - Cookies are small pieces of data stored in the user's
browser. - Sessions store user information on the server. - A session ID
is generally stored in a browser cookie. - Sessions help maintain user
information between requests.

**Install:**

``` bash
npm install express express-session cookie-parser
```

**Program (`app.js`):**

``` javascript
const express = require('express');
const session = require('express-session');
const cookieParser = require('cookie-parser');

const app = express();

app.use(cookieParser());

app.use(session({
    secret: 'mysecret',
    resave: false,
    saveUninitialized: true
}));

app.get('/', (req, res) => {
    res.cookie('username', 'Ravi');
    req.session.username = 'Ravi';
    res.send("Cookie and Session Created");
});

app.get('/profile', (req, res) => {
    res.send(
        "Cookie: " + req.cookies.username +
        "<br>Session: " + req.session.username
    );
});

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

**Output:**\
Open `/` first, then open `/profile`.

``` text
Cookie: Ravi
Session: Ravi
```

### 3(b) User authentication

**Aim:**\
To write a Node.js program to demonstrate user authentication using
ExpressJS.

**Description:**\
Authentication verifies the identity of a user. The user enters a
username and password. The application checks whether the entered
details are correct. If they match, login is successful; otherwise, an
error message is displayed.

**Program (`app.js`):**

``` javascript
const express = require('express');
const app = express();

app.use(express.urlencoded({ extended: true }));

app.get('/', (req, res) => {
    res.send(`
        <form method="POST" action="/login">
            Username: <input name="username"><br>
            Password: <input name="password" type="password"><br>
            <button type="submit">Login</button>
        </form>
    `);
});

app.post('/login', (req, res) => {
    const user = req.body.username;
    const pass = req.body.password;

    if (user === 'admin' && pass === '1234') {
        res.send("Login Successful");
    } else {
        res.send("Invalid Username or Password");
    }
});

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

**Output:**

Input:

``` text
Username: admin
Password: 1234
```

Result:

``` text
Login Successful
```

> Note: This is a basic demonstration. Real applications should store
> hashed passwords and use secure session-based authentication.

------------------------------------------------------------------------

## Experiment 4: ExpressJS -- Database, RESTful APIs

### 4(a) Connect MongoDB using Mongoose and perform CRUD operations

**Aim:**\
To write a Node.js program to connect MongoDB using Mongoose and perform
CRUD operations.

**Description:**\
Mongoose is an ODM (Object Data Modeling) library used to connect
Node.js applications with MongoDB. CRUD represents four basic database
operations:

1.  Create -- Insert new records.
2.  Read -- Retrieve records.
3.  Update -- Modify existing records.
4.  Delete -- Remove records.

**Install:**

``` bash
npm install express mongoose
```

**Program (`app.js`):**

``` javascript
const express = require('express');
const mongoose = require('mongoose');

const app = express();
app.use(express.json());

// Connect to MongoDB
mongoose.connect('mongodb://127.0.0.1:27017/college')
    .then(() => console.log("MongoDB Connected"))
    .catch(err => console.log(err));

// Create schema and model
const studentSchema = new mongoose.Schema({
    name: String,
    age: Number
});

const Student = mongoose.model('Student', studentSchema);

// CREATE
app.post('/add', async (req, res) => {
    const student = new Student(req.body);
    await student.save();
    res.send("Student Added");
});

// READ
app.get('/students', async (req, res) => {
    const data = await Student.find();
    res.json(data);
});

// UPDATE
app.put('/update/:id', async (req, res) => {
    await Student.findByIdAndUpdate(req.params.id, req.body);
    res.send("Student Updated");
});

// DELETE
app.delete('/delete/:id', async (req, res) => {
    await Student.findByIdAndDelete(req.params.id);
    res.send("Student Deleted");
});

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

**Output:** - `POST /add` -- Student Added. - `GET /students` --
Displays student records. - `PUT /update/id` -- Student Updated. -
`DELETE /delete/id` -- Student Deleted.

### 4(b) Develop a single page application using RESTful APIs

**Aim:**\
To develop a simple Single Page Application (SPA) using RESTful APIs.

**Description:**\
A Single Page Application updates its content without reloading the
entire page. RESTful APIs allow the frontend to communicate with the
backend using HTTP methods such as GET (retrieve), POST (insert), PUT
(update), and DELETE (remove).

**Program (`server.js`):**

``` javascript
const express = require('express');
const app = express();

app.use(express.json());
app.use(express.static('public'));

let students = [
    { id: 1, name: 'Ravi' },
    { id: 2, name: 'Ram' }
];

// GET API
app.get('/api/students', (req, res) => {
    res.json(students);
});

// POST API
app.post('/api/students', (req, res) => {
    const student = {
        id: Date.now(),
        name: req.body.name
    };

    students.push(student);
    res.json(student);
});

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

Create a folder named `public` and add `index.html`:

``` html
<!DOCTYPE html>
<html>
<body>
    <h2>Student Application</h2>

    <input id="name" placeholder="Enter Name">
    <button onclick="addStudent()">Add</button>

    <ul id="list"></ul>

    <script>
        async function loadStudents() {
            const response = await fetch('/api/students');
            const data = await response.json();

            document.getElementById('list').innerHTML =
                data.map(s => `<li>${s.name}</li>`).join('');
        }

        async function addStudent() {
            const name = document.getElementById('name').value;

            await fetch('/api/students', {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json'
                },
                body: JSON.stringify({ name })
            });

            loadStudents();
        }

        loadStudents();
    </script>
</body>
</html>
```

**Output:**

``` text
Student Application

Ravi
Ram
```

After entering another name and clicking Add, the new student appears
without reloading the page.

------------------------------------------------------------------------

## Experiment 5: ReactJS -- Render HTML, JSX, Components (Function & Class)

### 5(a) Write markup using JSX

**Aim:**\
To write a ReactJS program to display HTML markup using JSX.

**Description:**\
JSX stands for JavaScript XML. It allows us to write HTML-like code
inside JavaScript. JSX makes React code easier to understand and helps
create user interfaces.

**Program (`App.jsx`):**

``` jsx
function App() {
    return (
        <div>
            <h1>Welcome to ReactJS</h1>
            <p>This is JSX Example</p>
        </div>
    );
}

export default App;
```

**Output:**

``` text
Welcome to ReactJS
This is JSX Example
```

### 5(b) Create and nest functional and class components

**Aim:**\
To write a ReactJS program to create and nest components using
functional and class components.

**Description:**\
A component is a reusable part of a React application.

1.  Functional Component -- A component created using a JavaScript
    function.
2.  Class Component -- A component created using a JavaScript class.

Nesting means using one component inside another component.

**Program (`App.jsx`):**

``` jsx
import React from 'react';

// Functional Component
function Header() {
    return <h1>Welcome to My Website</h1>;
}

// Class Component
class Footer extends React.Component {
    render() {
        return <h3>Thank You</h3>;
    }
}

// Main Component
function App() {
    return (
        <div>
            <Header />
            <p>This is the Main Component</p>
            <Footer />
        </div>
    );
}

export default App;
```

**Output:**

``` text
Welcome to My Website
This is the Main Component
Thank You
```

------------------------------------------------------------------------

## Experiment 6: ReactJS -- Props and States, Styles, Respond to Events

### 6(a) Work with props and states

**Aim:**\
To write a ReactJS program to demonstrate props and states.

**Description:**

**Props:** - Props pass data from one component to another. - Props are
read-only. - They help share information between components.

**State:** - State stores data inside a component. - State can change
when an event occurs. - `useState()` is used to manage state in
functional components.

**Program (`App.jsx`):**

``` jsx
import React, { useState } from 'react';

// Child Component
function Student(props) {
    return <h2>Student Name: {props.name}</h2>;
}

// Main Component
function App() {
    const [count, setCount] = useState(0);

    return (
        <div>
            <Student name="Ravi" />
            <h2>Count: {count}</h2>

            <button onClick={() => setCount(count + 1)}>
                Increase
            </button>
        </div>
    );
}

export default App;
```

**Output:**

``` text
Student Name: Ravi
Count: 0
```

After clicking Increase, the count becomes 1, 2, 3, and so on.

### 6(b) Respond to events

**Aim:**\
To write a ReactJS program to demonstrate event handling.

**Description:**\
Events are actions performed by users, such as clicking a button, typing
text, or submitting a form. React uses event handlers to respond to
these actions. For example, `onClick` handles button clicks.

**Program (`App.jsx`):**

``` jsx
function App() {
    function showMessage() {
        alert("Button Clicked Successfully!");
    }

    return (
        <div>
            <h2>Event Handling Example</h2>
            <button onClick={showMessage}>Click Me</button>
        </div>
    );
}

export default App;
```

**Output:**\
Clicking the button displays:

``` text
Button Clicked Successfully!
```

------------------------------------------------------------------------

## Experiment 7: ReactJS -- Conditional Rendering, Rendering Lists, React Forms

### 7(a) Conditional rendering

**Aim:**\
To write a ReactJS program to demonstrate conditional rendering.

**Description:**\
Conditional rendering means displaying different content based on a
condition. React uses JavaScript conditions such as `if`, `else`, and
the ternary operator to display content. For example, it can display
Login or Logout based on the user's login status.

**Program (`App.jsx`):**

``` jsx
function App() {
    const isLoggedIn = true;

    return (
        <div>
            <h2>Conditional Rendering</h2>

            {isLoggedIn ?
                <h3>Welcome User!</h3> :
                <h3>Please Login</h3>
            }
        </div>
    );
}

export default App;
```

**Output:**

``` text
Conditional Rendering
Welcome User!
```

### 7(b) Rendering lists

**Aim:**\
To write a ReactJS program to display a list of items using ReactJS.

**Description:**\
List rendering displays multiple items in React. The JavaScript `map()`
function converts an array of items into a list of elements. The `key`
attribute helps React identify each item uniquely.

**Program (`App.jsx`):**

``` jsx
function App() {
    const students = ["Ravi", "Ram", "Raju", "John"];

    return (
        <div>
            <h2>Student List</h2>
            <ul>
                {students.map((student, index) => (
                    <li key={index}>{student}</li>
                ))}
            </ul>
        </div>
    );
}

export default App;
```

**Output:**

``` text
Student List
Ravi
Ram
Raju
John
```

------------------------------------------------------------------------

## Experiment 8: ReactJS -- React Router, Updating the Screen

### 8(a) Route to different pages using React Router

**Aim:**\
To write a ReactJS program to navigate between different pages using
React Router.

**Description:**\
React Router is a library used for navigation between different
components in a React application. It allows users to move between pages
without reloading the entire website.

-   `BrowserRouter` -- Enables routing.
-   `Routes` -- Contains different routes.
-   `Route` -- Defines a particular route.
-   `Link` -- Provides navigation links.

**Install:**

``` bash
npm install react-router-dom
```

**Program (`App.jsx`):**

``` jsx
import {
    BrowserRouter,
    Routes,
    Route,
    Link
} from 'react-router-dom';

function Home() {
    return <h2>Home Page</h2>;
}

function About() {
    return <h2>About Page</h2>;
}

function Contact() {
    return <h2>Contact Page</h2>;
}

function App() {
    return (
        <BrowserRouter>
            <nav>
                <Link to="/">Home</Link> |
                <Link to="/about">About</Link> |
                <Link to="/contact">Contact</Link>
            </nav>

            <Routes>
                <Route path="/" element={<Home />} />
                <Route path="/about" element={<About />} />
                <Route path="/contact" element={<Contact />} />
            </Routes>
        </BrowserRouter>
    );
}

export default App;
```

**Output:**\
The page displays Home, About, and Contact links. Clicking each link
displays its corresponding page without a full page reload.

### 8(b) Update the screen

**Aim:**\
To write a ReactJS program to update the screen dynamically using state.

**Description:**\
React updates the screen whenever the state of a component changes. The
`useState()` hook stores and updates values. When the state changes,
React automatically re-renders the component.

**Program (`App.jsx`):**

``` jsx
import React, { useState } from 'react';

function App() {
    const [message, setMessage] = useState("Welcome to React");

    function updateMessage() {
        setMessage("Screen Updated Successfully!");
    }

    return (
        <div>
            <h2>{message}</h2>
            <button onClick={updateMessage}>Update Screen</button>
        </div>
    );
}

export default App;
```

**Output:**

Before clicking:

``` text
Welcome to React
```

After clicking:

``` text
Screen Updated Successfully!
```

------------------------------------------------------------------------

## Experiment 9: ReactJS -- Hooks, Sharing Data Between Components

### 9(a) Understand the importance of using Hooks

**Aim:**\
To write a ReactJS program to understand the importance of Hooks in
React.

**Description:**\
Hooks are special functions in React that allow functional components to
use React features.

-   `useState()` manages state.
-   `useEffect()` performs side effects such as updating the page title
    or fetching data.

Hooks make functional components easier to write and manage.

**Program (`App.jsx`):**

``` jsx
import React, { useState, useEffect } from 'react';

function App() {
    const [count, setCount] = useState(0);

    useEffect(() => {
        document.title = "Count: " + count;
    }, [count]);

    return (
        <div>
            <h2>Count: {count}</h2>
            <button onClick={() => setCount(count + 1)}>
                Increase
            </button>
        </div>
    );
}

export default App;
```

**Output:**\
Initially the page displays `Count: 0`. After clicking Increase, the
count changes to 1, 2, 3, and so on. The browser tab title also changes
according to the count.

### 9(b) Share data between components

**Aim:**\
To write a ReactJS program to demonstrate sharing data between
components using props.

**Description:**\
React allows components to share data using props. The parent component
passes data to the child component. The child component receives the
data through props and displays it.

**Program (`App.jsx`):**

``` jsx
import React from 'react';

// Child Component
function Student(props) {
    return <h2>Student Name: {props.name}</h2>;
}

// Parent Component
function App() {
    return (
        <div>
            <h1>Student Details</h1>
            <Student name="Ravi" />
            <Student name="Ram" />
            <Student name="Raju" />
        </div>
    );
}

export default App;
```

**Output:**

``` text
Student Details
Student Name: Ravi
Student Name: Ram
Student Name: Raju
```

------------------------------------------------------------------------

## Experiment 10: MongoDB -- Databases, Collections and Records

### 10(a) Create and drop databases and collections

**Aim:**\
To write MongoDB queries to create and drop databases and collections.

**Description:** - Database -- Stores collections. - Collection --
Stores multiple documents. - Document -- Stores data in key-value pairs.

MongoDB provides commands to create, display, and delete databases and
collections.

**Program (execute in MongoDB Shell -- `mongosh`):**

``` javascript
// Create or switch database
use College

// Create collection
db.createCollection("Students")

// Display databases
show dbs

// Display collections
show collections

// Insert a document
db.Students.insertOne({
    name: "Ravi",
    age: 20
})

// Drop collection
db.Students.drop()

// Drop database
db.dropDatabase()
```

**Output:**\
The shell confirms database selection, collection creation, insertion,
and deletion. The `drop()` command removes the collection, and
`dropDatabase()` removes the selected database.

### 10(b) Work with records using find(), limit(), sort(), createIndex(), and aggregate()

**Aim:**\
To write MongoDB queries to perform record operations using `find()`,
`limit()`, `sort()`, `createIndex()`, and `aggregate()`.

**Description:** 1. `find()` -- Displays documents from a collection. 2.
`limit()` -- Limits the number of documents displayed. 3. `sort()` --
Sorts documents in ascending or descending order. 4. `createIndex()` --
Creates an index to improve searching. 5. `aggregate()` -- Performs
operations such as grouping and calculating values.

**Program (execute in MongoDB Shell -- `mongosh`):**

``` javascript
// Select database
use College

// Insert records
db.Students.insertMany([
    {name: "Ravi", age: 20, marks: 85},
    {name: "Ram", age: 21, marks: 90},
    {name: "Raju", age: 19, marks: 75},
    {name: "John", age: 22, marks: 80}
])

// 1. Find all records
db.Students.find()

// 2. Limit records
db.Students.find().limit(2)

// 3. Sort records by marks
// 1 = Ascending, -1 = Descending
db.Students.find().sort({marks: -1})

// 4. Create index
db.Students.createIndex({name: 1})

// 5. Aggregate records and calculate average marks
db.Students.aggregate([
    {
        $group: {
            _id: null,
            averageMarks: {$avg: "$marks"}
        }
    }
])
```

**Output:** - `find()` -- Displays all student records. - `limit(2)` --
Displays only two records. - `sort({marks: -1})` -- Displays students in
descending order of marks. - `createIndex()` -- Creates an index on the
`name` field. - `aggregate()` -- Calculates the average marks.

``` text
averageMarks: 82.5
```

------------------------------------------------------------------------

## Basic Setup and Commands

### ExpressJS setup

``` bash
mkdir express-project
cd express-project
npm init -y
npm install express
node app.js
```

Open `http://localhost:3000` in the browser.

### ReactJS setup using Vite

``` bash
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install
npm run dev
```

Open the local URL displayed in the terminal.

### MongoDB setup

1.  Install MongoDB Community Server.
2.  Open MongoDB Shell (`mongosh`).
3.  Execute the MongoDB queries.

------------------------------------------------------------------------

## Quick Viva Questions

  -----------------------------------------------------------------------
  Question                            Answer
  ----------------------------------- -----------------------------------
  What is ExpressJS?                  A Node.js web application
                                      framework.

  What is middleware?                 A function that executes between
                                      request and response.

  What is routing?                    Directing requests to different
                                      URLs.

  What is EJS?                        Embedded JavaScript templating
                                      engine.

  What are cookies?                   Small data stored in the browser.

  What is a session?                  Server-side storage of user
                                      information.

  What is authentication?             Verifying the identity of a user.

  What is Mongoose?                   An ODM library for MongoDB.

  What is CRUD?                       Create, Read, Update, and Delete.

  What is JSX?                        JavaScript XML.

  What are components?                Reusable parts of a React
                                      application.

  What are props?                     Data passed between components.

  What is state?                      Data managed inside a component.

  What are Hooks?                     Functions that provide React
                                      features to functional components.

  What is React Router?               A library used for navigation in
                                      React.

  What is MongoDB?                    A NoSQL database.

  What is a collection?               A group of MongoDB documents.

  What is a document?                 A record containing key-value
                                      pairs.

  What is REST API?                   An interface that allows
                                      applications to communicate using
                                      HTTP methods.

  What is SPA?                        Single Page Application.
  -----------------------------------------------------------------------
