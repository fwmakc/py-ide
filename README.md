# Python Code Runner with Vue.js

This is a Vue.js 3 application with TypeScript that allows you to run Python code directly in your browser using Pyodide (Python compiled to WebAssembly).

## Features

- Write and execute Python code in the browser
- Interactive console with input/output support
- Error handling and display
- Real-time output display
- Additional information modal

## Project Structure

```
/workspace/
├── index.html              # Main HTML file
├── package.json            # Project dependencies and scripts
├── tsconfig.json           # TypeScript configuration
├── tsconfig.node.json      # Node-specific TypeScript configuration
├── vite.config.ts          # Vite configuration
├── src/
│   ├── main.ts             # Entry point
│   ├── App.vue             # Main application component
│   └── shims-vue.d.ts      # Vue type definitions
└── README.md               # This file
```

## How It Works

The application loads Pyodide from a CDN (https://cdn.jsdelivr.net/pyodide/v0.26.0/full/pyodide.js) which provides a Python runtime in the browser using WebAssembly. This allows Python code to be executed directly in the browser without a backend server.

## To Run the Application

Since the environment has memory constraints that prevent installing dependencies directly, you can run this application in several ways:

### Option 1: Using a local development environment
1. Copy the project files to your local machine
2. Run `npm install` to install dependencies
3. Run `npm run dev` to start the development server
4. Open your browser to the displayed URL

### Option 2: Using online IDEs
1. Create a new project in an online IDE like StackBlitz or CodeSandbox
2. Copy all the files to the online IDE
3. Install dependencies using the IDE's interface
4. Run the application

### Option 3: Manual setup
1. Make sure you have Node.js installed
2. Navigate to the project directory
3. Run `npm install` (or `npm install --legacy-peer-deps` if you encounter issues)
4. Run `npm run dev` to start the development server

## Usage

1. Enter Python code in the textarea
2. Click the "Start" button to execute the code
3. View the output in the console window
4. Use the "Clear Console" button to clear the output
5. Click "About" to see information about the application

## Example Code

The application comes pre-loaded with example code:
```python
print("Hello, World!")
name = input("What's your name? ")
print(f"Nice to meet you, {name}!")
x = 5
y = 3
print(f"{x} + {y} = {x + y}")
```

## Notes

- Some Python libraries might not be available due to browser limitations
- The application uses Pyodide which has some differences from standard Python
- Input functionality is simulated through UI elements
