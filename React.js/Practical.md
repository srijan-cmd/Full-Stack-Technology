# React.js Practical

## 1. Aim
To create and execute a simple React.js application using Vite and display a welcome message in the browser.

## 2. Requirements
- Node.js
- npm (Node Package Manager)
- Visual Studio Code
- React.js
- Vite

## 3. Procedure

**Step 1: Create a React Project**

Open the terminal and execute:

```bash
npm create vite@latest my-react-app -- --template react
```

**Step 2: Navigate to the Project Folder**

```bash
cd my-react-app
```

**Step 3: Install Dependencies**

```bash
npm install
```

**Step 4: Start the Development Server**

```bash
npm run dev
```

Open the local URL displayed in the terminal in a web browser.

## 4. Program

Open `src/App.jsx` and write the following code:

```jsx
function App() {
  return (
    <div>
      <h1>Welcome to React.js!</h1>
      <h2>My First React Application</h2>
      <p>Hello! I am learning Full Stack Technology.</p>
      <p>React makes it easy to build interactive user interfaces.</p>
    </div>
  );
}

export default App;
```

## 5. Output

The browser displays:

- Welcome to React.js!
- My First React Application
- Hello! I am learning Full Stack Technology.
- React makes it easy to build interactive user interfaces.

## 6. Result

Thus, a simple React.js application was successfully created and executed using Vite. The application displayed the welcome message in the web browser.
