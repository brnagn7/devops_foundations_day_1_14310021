# Vervium Cloud AI

A simple Node.js web application built with Express and EJS that displays example dashboard metrics.

## Prerequisites

Install a supported LTS version of Node.js from [nodejs.org](https://nodejs.org/). npm is included with the standard Node.js installation.

Verify the installation:

```bash
node --version
npm --version
```

## Installation

1. Open a terminal and navigate to the project directory containing `app.js` and `package.json`.
2. Install the project dependencies:

   ```bash
   npm install
   ```

   If Express and EJS are not already listed as dependencies in `package.json`, install them first:

   ```bash
   npm install express ejs
   ```

## Run the application

Start the server:

```bash
npm start
```

Open [http://localhost:8080](http://localhost:8080) in your browser.

The server uses port 8080 by default, or the port specified by the `PORT` environment variable.

To stop the server, press `Ctrl+C` in the terminal.

## Project structure

```text
vervium-cloud-ai/
├── app.js
├── package.json
├── README.md
└── views/
    └── hello.ejs
```

- `app.js`: Express server and application routes.
- `package.json`: Project metadata, dependencies, and npm scripts.
- `views/hello.ejs`: EJS template rendered by the home route.
