# Angular – Installation

## 1. Aim
To install Angular CLI and set up an Angular development environment on a Windows system.

## 2. System Requirements
- Windows 10 or later
- Node.js
- npm (Node Package Manager)
- Visual Studio Code
- Internet connection

## 3. Software Required
1. Node.js
2. npm
3. Angular CLI
4. Visual Studio Code

## 4. Installation Procedure

### Step 1: Verify Node.js and npm

Open the terminal and execute:

```bash
node -v
npm -v
```

These commands display the installed Node.js and npm versions.

### Step 2: Install Angular CLI

Execute the following command:

```bash
npm install -g @angular/cli
```

This command installs Angular Command Line Interface globally.

### Step 3: Verify Angular CLI Installation

Execute:

```bash
ng version
```

This displays the Angular CLI and related environment versions.

### Step 4: Create an Angular Project

Execute:

```bash
ng new my-angular-app
```

Choose the following configuration options during project creation:

- Stylesheet: CSS
- Server-Side Rendering (SSR): No
- AI Tool Integration: None
- Angular Analytics: Disabled

### Step 5: Navigate to the Project Folder

```bash
cd my-angular-app
```

### Step 6: Start the Angular Application

Execute:

```bash
ng serve --open
```

This compiles the Angular application and starts the development server. The application opens automatically in the browser.

The default local development address is:

`http://localhost:4200/`

## 5. Important Angular CLI Commands

| Command | Purpose |
|---|---|
| `ng version` | Displays Angular CLI version |
| `ng new my-angular-app` | Creates a new Angular project |
| `ng serve --open` | Starts the development server |
| `ng build` | Builds the application |
| `ng generate component name` | Generates a component |

## 6. Project Structure

- `src/` – Contains application source files.
- `src/app/` – Contains Angular components and application logic.
- `src/main.ts` – Application entry point.
- `src/styles.css` – Global stylesheet.
- `angular.json` – Angular project configuration.
- `package.json` – Contains project dependencies and scripts.
- `node_modules/` – Contains installed packages.

## 7. Result

Angular CLI was successfully installed and verified. A new Angular project named `my-angular-app` was created, and the development server was started successfully. The application was opened in the web browser.

**Note:** Git was not available in the initial terminal environment, resulting in a Git-related warning during project creation. However, the Angular project and its packages were created successfully.
