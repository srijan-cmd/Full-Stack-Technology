# Angular Practical

## 1. Aim

To create and execute a simple Angular application using Angular CLI and display a welcome message in the web browser.

## 2. Requirements

- Node.js
- npm (Node Package Manager)
- Angular CLI
- Visual Studio Code
- Web Browser

## 3. Procedure

### Step 1: Install Angular CLI

Open the terminal and execute:

```bash
npm install -g @angular/cli
```

### Step 2: Create an Angular Project

Execute:

```bash
ng new my-angular-app
```

Select CSS as the stylesheet option and choose No for Server-Side Rendering.

### Step 3: Navigate to the Project Folder

```bash
cd my-angular-app
```

### Step 4: Start the Angular Application

Execute:

```bash
ng serve --open
```

The development server starts and opens the application in the browser.

### Step 5: Write the Program

Open the following file:

`src/app/app.html`

Replace the existing content with:

```html
<div class="container">
  <h1>Welcome to Angular!</h1>
  <h2>My First Angular Application</h2>
  <p>Hello! I am learning Full Stack Technology.</p>
  <p>Angular helps developers build dynamic web applications.</p>
</div>
```

Save the file using Ctrl + S.

## 4. Output

The browser displays the following content:

**Welcome to Angular!**

**My First Angular Application**

Hello! I am learning Full Stack Technology.

Angular helps developers build dynamic web applications.

## 5. Result

Thus, a simple Angular application was successfully created using Angular CLI and executed in the web browser. The application displayed the customized welcome message successfully.
