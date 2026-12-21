# React.js Installation and Setup

## 1. System Requirements

- Windows 10 or later.
- Node.js.
- npm (Node Package Manager).
- Visual Studio Code.
- Internet connection.

## 2. Introduction to Installation

React.js projects can be created using tools such as Vite. Vite provides a fast development environment for building modern React applications.

## 3. Installation Procedure

### Step 1: Verify Node.js

```bash
node -v
```

### Step 2: Verify npm

```bash
npm -v
```

### Step 3: Create a React Project Using Vite

```bash
npm create vite@latest my-react-app -- --template react
```

This command creates a new React project using the Vite React template.

### Step 4: Navigate to the Project Folder

```bash
cd my-react-app
```

### Step 5: Install Dependencies

```bash
npm install
```

This installs the packages required by the React application.

### Step 6: Start the Development Server

```bash
npm run dev
```

Vite starts the development server and displays a local URL, usually:

```text
http://localhost:5173/
```

### Step 7: Open the Application

Open the displayed URL in a web browser to view the React application.

## 4. Important Files and Folders

- `package.json` – Contains project details and dependencies.
- `src/` – Contains React source code.
- `src/App.jsx` – Main application component.
- `src/main.jsx` – Entry point of the React application.
- `index.html` – Main HTML file.
- `node_modules/` – Contains installed dependencies.

## 5. Result

React.js was set up successfully using Vite. The development server was started, and the React application was made available through a local browser URL.
