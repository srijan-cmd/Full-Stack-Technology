# Express.js Practical Implementation

## 1. Aim

To develop and execute a simple web server using Express.js and display a response in a web browser.

## 2. Requirements

- Node.js
- npm (Node Package Manager)
- Express.js
- Visual Studio Code
- Google Chrome or any web browser

## 3. Procedure

1. Open the existing Express.js project folder in Visual Studio Code.
2. Verify Express.js installation using `npm list express`.
3. Create or open the JavaScript file named `app.js`.
4. Import the Express module.
5. Create an Express application.
6. Define a GET route for the home page.
7. Configure the server to listen on port 3000.
8. Execute the application using Node.js.
9. Open the browser and visit `http://localhost:3000`.

## 4. Source Code

**File Name: app.js**

```javascript
const express = require('express');

const app = express();

app.get('/', (req, res) => {
    res.send('Welcome to my Express.js Application!');
});

app.listen(3000, () => {
    console.log('Express server running on port 3000');
});
```

## 5. Execution Command

```bash
node app.js
```

## 6. Terminal Output

```text
Express server running on port 3000
```

## 7. Browser Output

**URL:** http://localhost:3000

**Displayed Message:**

Welcome to my Express.js Application!

## 8. Screenshots

### Screenshot 1: Express.js Server Execution

![Express.js Server Execution](Screenshots/express-terminal.png)

### Screenshot 2: Express.js Browser Output

![Express.js Browser Output](Screenshots/express-browser.png)

## 9. Result

The Express.js application was successfully developed and executed. The server listened on port 3000 and displayed the expected response in the web browser.
