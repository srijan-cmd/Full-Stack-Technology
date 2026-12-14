# Node.js Installation and Setup

## 1. System Requirements

The following requirements are needed to install and use Node.js:

- Operating System: Windows 10 or later
- Internet connection
- Node.js installer
- Visual Studio Code (recommended)
- Command Prompt or Terminal

## 2. Downloading Node.js

1. Open the official Node.js website: https://nodejs.org/
2. Download the recommended LTS (Long Term Support) version for Windows.
3. Select the Windows Installer (.msi) file.
4. Open the downloaded installer.

## 3. Installation Procedure

1. Run the downloaded `.msi` installer.
2. Accept the licence agreement.
3. Select the destination folder.
4. Keep the default installation components selected.
5. Ensure that the option to add Node.js to PATH is enabled.
6. Complete the installation by clicking Install.
7. Restart the terminal or Visual Studio Code if it was already open.

## 4. Verifying the Installation

Open Command Prompt and execute the following commands:

**Check Node.js version:**

```bash
node -v
```

**Check npm version:**

```bash
npm -v
```

If the commands display version numbers, Node.js and npm have been installed successfully.

## 5. Understanding npm

npm stands for Node Package Manager. It is installed along with Node.js.

It is used to:

- Install JavaScript packages.
- Manage project dependencies.
- Update and remove packages.
- Run project scripts.

## 6. Creating a Node.js Project

Follow these steps to create a basic Node.js project:

**Step 1:** Create a project folder.

```bash
mkdir my-node-project
cd my-node-project
```

**Step 2:** Initialize the project.

```bash
npm init -y
```

This creates a `package.json` file containing project information and configuration.

**Step 3:** Create a JavaScript file named `app.js`.

**Step 4:** Execute the application.

```bash
node app.js
```

## 7. Result

Node.js was successfully installed and configured on the Windows system. The installation was verified using the `node -v` and `npm -v` commands.

The environment is now ready for developing and executing JavaScript applications outside a web browser.
