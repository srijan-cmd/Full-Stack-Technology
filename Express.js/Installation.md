# Express.js Installation and Setup

## 1. System Requirements

- Windows 10 or later.
- Node.js installed.
- npm (Node Package Manager).
- Visual Studio Code.
- Internet connection.

## 2. Introduction to Installation

Express.js is installed as a Node.js package using npm. It does not require a separate system-level installer.

## 3. Installation Procedure

### Step 1: Verify Node.js

Open Command Prompt or the VS Code terminal and execute:

```bash
node -v
```

### Step 2: Verify npm

Execute:

```bash
npm -v
```

### Step 3: Create a Project Folder

```bash
mkdir express-project
cd express-project
```

### Step 4: Initialize the Project

Execute:

```bash
npm init -y
```

This creates a `package.json` file containing project details and dependency information.

### Step 5: Install Express.js

Execute:

```bash
npm install express
```

This downloads Express.js and adds it to the project's dependencies.

### Step 6: Verify Installation

Execute:

```bash
npm list express
```

If Express.js appears in the dependency list, the installation is successful.

## 4. Important Files Created

- `package.json` – Stores project information and dependencies.
- `package-lock.json` – Records the exact dependency versions.
- `node_modules` – Contains installed packages, including Express.js.

## 5. Result

Express.js was successfully installed using npm and is ready for backend web application development.
