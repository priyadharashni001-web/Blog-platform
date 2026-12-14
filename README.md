# Blog Platform with Comments

A complete full-stack blogging platform built with **Node.js**, **Express**, **JWT Authentication**, and a responsive **HTML/CSS/JavaScript** frontend.

## Features
- **User Authentication:** Register, Login, and JWT-secured sessions with `bcryptjs` password hashing.
- **Blog CRUD Operations:** Create, read, edit, and delete blog posts (restricted to post authors).
- **Interactive Comments:** Authenticated users can comment on posts and delete their own comments.
- **RESTful API & Database Persistence:** Clean REST endpoints backed by automatic JSON storage (`database.json`) — zero external database setup required.

## How to Run Locally
1. Extract the ZIP folder and open a terminal inside `blog-platform-with-comments`.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the server:
   ```bash
   npm start
   ```
4. Open your browser and visit: `http://localhost:3000`

## API Endpoints
- `POST /api/auth/register` — Register a new user
- `POST /api/auth/login` — Login and receive JWT token
- `GET /api/posts` — Fetch all blog posts
- `POST /api/posts` — Create a new post (Auth required)
- `PUT /api/posts/:id` — Edit a post (Author only)
- `DELETE /api/posts/:id` — Delete a post (Author only)
- `POST /api/posts/:id/comments` — Add a comment (Auth required)
- `DELETE /api/posts/:postId/comments/:commentId` — Delete a comment
