# CAVALRY X: Equestrian and Sports Club Management System

CAVALRY X is a full stack web application built for an equestrian and sports club. It includes a public website, horse booking system, tracks, games, online shop, membership plans, user dashboard and a complete admin panel.

## Features

### Public Website

- Home page with club introduction
- Horses listing and horse detail pages
- Riding tracks listing and track detail pages
- Games listing and game detail pages
- Online shop with product detail pages
- Cart and checkout system
- Membership plans
- About page
- Booking form

### User Account

- Signup and login
- Navbar account menu with DP, name and email
- User dashboard
- My bookings
- My orders
- Membership information
- Profile page
- Logout

### Admin Panel

- Admin dashboard
- Manage horses
- Add and edit horse with photo upload
- Manage tracks
- Manage games
- Manage products
- Manage bookings
- Manage users
- Manage orders
- Manage memberships
- Booking and order status updates

### Backend

- User and admin roles
- Protected user routes
- Protected admin routes
- Booking management
- Order management
- Membership management
- Product management
- Horse, track and game management
- Image upload support

## Tech Stack

### Frontend

- React
- Vite
- React Router
- Plain CSS
- JavaScript

### Backend

- Node.js
- Express
- MongoDB
- Mongoose
- JWT authentication
- bcrypt password hashing

## Project Structure

```text
CAVALRY_X
|-- cavalryx-frontend
|   |-- public
|   |   `-- images
|   `-- src
|       |-- components
|       |-- context
|       |-- pages
|       |   |-- admin
|       |   `-- user
|       `-- styles
|-- cavalryx-backend
|   |-- config
|   |-- controllers
|   |-- middleware
|   |-- models
|   |-- routes
|   `-- server.js
|-- README.md
`-- .gitignore
```

## API Areas

- Auth API
- Horses API
- Tracks API
- Games API
- Products API
- Bookings API
- Orders API
- Membership API
- Users API
- Admin API

## Environment Variables

Create a `.env` file inside `cavalryx-backend`:

```env
PORT=5001
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
CLIENT_URL=http://localhost:5173
```

Create a `.env` file inside `cavalryx-frontend`:

```env
VITE_API_URL=http://localhost:5001/api
```

Never upload real `.env` files, passwords or secret keys to GitHub.

## Run Backend

```bash
cd cavalryx-backend
npm install
npm run dev
```

If `npm run dev` does not work, use:

```bash
node server.js
```

Backend runs on:

```text
http://localhost:5001
```

## Run Frontend

Open a second terminal:

```bash
cd cavalryx-frontend
npm install
npm run dev
```

Frontend will open on the local address shown in the terminal.

## User Roles

- User: Can book rides, buy products, view bookings, view orders and manage profile.
- Admin: Can manage horses, tracks, games, products, bookings, users, orders and memberships.

## Project Status

This project is currently in development. User dashboard, admin panel and backend connection are being completed and tested.

## Author

Developed as a university full stack web development project.