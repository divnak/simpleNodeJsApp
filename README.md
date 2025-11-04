# Simple Node.js App

A minimal Node.js application built with Express.

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm

### Installation

```bash
npm install
```

### Running the App

```bash
# Start the server
npm start

# Or run in development mode with nodemon (auto-restart)
npm run dev
```

The server will start on `http://localhost:3000`

## Available Routes

- `GET /` - Welcome message with timestamp
- `GET /health` - Health check endpoint
- `GET /api/hello?name=YourName` - Personalized greeting

## Examples

```bash
# Test the root endpoint
curl http://localhost:3000/

# Test with a name parameter
curl http://localhost:3000/api/hello?name=Alice

# Health check
curl http://localhost:3000/health
```

## Project Structure

```
simpleNodeJsApp/
├── index.js          # Main application file
├── package.json      # Project dependencies and scripts
├── .gitignore        # Git ignore rules
└── README.md         # This file
```

## Next Steps

- Add more routes and endpoints
- Add middleware (logging, error handling)
- Connect to a database
- Add environment configuration
- Write tests
- Deploy to a cloud platform
