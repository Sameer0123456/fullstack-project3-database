# DecodeLabs Full Stack Development - Project 3: Database Integration

## Overview
This project demonstrates database integration using Prisma ORM with SQLite, Express.js backend, and a simple frontend for CRUD operations on Users and Tasks.

## Project Structure
```
.
├── backend/
│   ├── prisma/
│   │   └── schema.prisma
│   ├── server.js
│   ├── .env
│   └── package.json
├── frontend/
│   └── public/
│       └── index.html
└── README.md
```

## Setup Instructions

### Backend
1. `cd backend`
2. `npm install`
3. `npx prisma generate`
4. `npx prisma db push` (or migrate)
5. `npm start`

### Frontend
Open `frontend/public/index.html` in browser. Ensure backend is running on http://localhost:5000

## Features
- User creation and listing
- Task CRUD (Create, Read, Update not fully in UI but backend supports, Delete)
- Relational data (Tasks belong to Users)
- RESTful API

This fulfills the requirements of schema design, CRUD operations, and proper data handling for Project 3.

Contact DecodeLabs for any issues.
