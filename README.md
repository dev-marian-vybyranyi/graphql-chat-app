# GraphQL Chat App

A full-stack real-time chat application built with GraphQL, React, and Node.js.

## Project Structure

This repository is split into two main directories:

- **`client/`**: The frontend application.
  - Built with **React** and **Vite**.
  - Uses `@apollo/client` for communicating with the GraphQL API.
  - Styled with **Bulma** CSS framework.
- **`server/`**: The backend server.
  - Built with **Node.js**, **Express**, and **Apollo Server** (`@apollo/server`).
  - Supports real-time capabilities via WebSockets (`graphql-ws`, `graphql-subscriptions`).
  - Uses a **SQLite** database (`better-sqlite3`) and **Knex.js** as a query builder.
  - Implements JWT-based authentication.

## Getting Started

### Prerequisites
Make sure you have Node.js installed on your machine.

### Running the Backend

1. Navigate to the server folder:
   ```bash
   cd server
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the server (runs with nodemon):
   ```bash
   npm start
   ```
   The backend usually runs on `http://localhost:9000/graphql`.

### Running the Frontend

1. Open a new terminal and navigate to the client folder:
   ```bash
   cd client
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
   The frontend will be accessible at the local URL provided by Vite (typically `http://localhost:5173`).
