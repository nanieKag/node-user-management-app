# Node User Management App

A clean, public rebuild of a Node.js user-management project, created from scratch with a security-first approach. This repository contains no copied secrets, environment files, or history from the earlier project.

## Purpose

To provide a clear, maintainable foundation for managing user accounts in a web application, and to demonstrate structured back-end development with Node.js and Express.

## Tech stack

- Node.js
- Express
- MySQL (planned database layer)
- MVC architecture (models, views, controllers, routes, middleware)
- dotenv for local configuration (values never committed)

## Features

Planned / in-progress scope:

- User registration and sign-in
- User listing, creation, editing, and deletion (CRUD)
- Form validation and clear error handling
- Protected routes for authenticated users
- Role-based access control
- Passwords hashed with a modern algorithm (for example bcrypt or Argon2) — never stored or compared in plaintext

## Project status

This is a clean rebuild in progress. The repository foundation (documentation, `.gitignore`, and `package.json`) is in place; application code will be added incrementally in small, reviewed commits.

## Getting started

### Prerequisites

- Node.js 18 or later
- npm
- MySQL (for the database-backed features)

### Setup

```bash
git clone https://github.com/nanieKag/node-user-management-app.git
cd node-user-management-app
npm install
cp .env.example .env
```

Then edit your local `.env` file with your own values (see below) and start the app:

```bash
npm start
```

For development with automatic restarts, once the entry point is added:

```bash
npm run dev
```

## Environment variables

Create a local `.env` file based on `.env.example`. Never commit a real `.env` file.

```env
PORT=3000
NODE_ENV=development
DB_HOST=localhost
DB_PORT=3306
DB_NAME=node_user_management
DB_USER=your_database_user
DB_PASSWORD=your_database_password
SESSION_SECRET=replace_with_a_long_random_secret
```

## Security

- No secrets, credentials, or `.env` files are committed to this repository.
- Passwords must be hashed with bcrypt or Argon2 and never stored in plaintext.
- Use parameterised queries to prevent SQL injection.
- Validate and sanitise all user input.
- Keep session secrets long, random, and only in environment variables.
- Rotate any credential that has ever been exposed elsewhere.

## Roadmap

- [ ] Application entry point and Express server setup
- [ ] Database connection and user model
- [ ] Authentication (registration, sign-in, sign-out)
- [ ] User CRUD interface
- [ ] Role-based access control
- [ ] Automated tests
- [ ] Deployment guide

## Licence

No licence has been chosen yet. All rights reserved unless a licence file is added.
