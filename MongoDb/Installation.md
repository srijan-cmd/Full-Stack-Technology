# MongoDB – Installation

## 1. Aim
To install MongoDB on a Windows system and configure the environment required to work with MongoDB databases.

## 2. System Requirements
- Windows 10 or later
- Internet connection
- Sufficient disk space
- Administrator privileges for installation

## 3. Software Required
1. MongoDB Community Server
2. MongoDB Shell (mongosh)
3. MongoDB Compass
4. Visual Studio Code (optional)

## 4. Installation Procedure

### Step 1: Download MongoDB Community Server
1. Visit the official MongoDB website: https://www.mongodb.com/try/download/community
2. Select Windows as the operating system.
3. Select MSI as the package.
4. Download the installer.

### Step 2: Install MongoDB Community Server
1. Open the downloaded MSI installer.
2. Accept the license agreement.
3. Select Complete installation.
4. Choose to install MongoDB as a Windows Service.
5. Complete the installation process.

### Step 3: Install MongoDB Compass
MongoDB Compass is a graphical user interface used to connect to databases, view collections and manage documents.

It can be installed using the Compass option in the server installation wizard or downloaded separately from:

https://www.mongodb.com/try/download/compass

### Step 4: Install MongoDB Shell
1. Visit https://www.mongodb.com/try/download/shell
2. Select Windows as the platform.
3. Select MSI as the package.
4. Download and run the installer.
5. Follow the installation instructions and click Finish.

### Step 5: Verify Installation
Open Command Prompt or the VS Code terminal and execute:

```bash
mongosh --version
```

This command displays the installed MongoDB Shell version when the command is correctly configured in the system PATH.

**Note:** MongoDB Shell was installed, but the `mongosh` command could not initially be recognized in the terminal. PATH configuration and verification are pending.

## 5. Important Commands

| Command | Purpose |
|---|---|
| `mongosh` | Opens MongoDB Shell |
| `show dbs` | Lists available databases |
| `use college` | Switches to a database |
| `show collections` | Lists collections |

## 6. Result

MongoDB Community Server, MongoDB Compass and MongoDB Shell were installed on the Windows system. The MongoDB Shell command-line configuration is pending verification.
