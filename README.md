# Food ERP

A production-ready Food ERP web application for a food manufacturing business selling Idli Batter, Dosa Batter, Paniyaram Batter, and Appam Batter.

## Features
- React.js frontend with Tailwind CSS
- Express.js REST API with MongoDB
- JWT authentication and role-based authorization
- Product, order, inventory, and reporting management
- PDF invoice generation and email notifications

## Folder Structure
- `backend/`: Express API, models, routes, controllers, middleware
- `frontend/`: Vite React application with pages and components

## Setup
1. Install backend dependencies:
   ```bash
   cd backend
   npm install
   ```
2. Install frontend dependencies:
   ```bash
   cd ../frontend
   npm install
   ```
3. Create `backend/.env` from `.env.example` and `frontend/.env` from `.env.example`.
4. Seed sample data:
   ```bash
   cd backend
   npm run seed
   ```
5. Run backend:
   ```bash
   cd backend
   npm run dev
   ```
6. Run frontend:
   ```bash
   cd frontend
   npm run dev
   ```

## Notes
- Add MongoDB connection string, JWT secret, email SMTP credentials, and Cloudinary config in `backend/.env`.
- Add `VITE_API_URL=http://localhost:5000/api` in `frontend/.env`.
- Seeded sample users are:
  - admin@fooderp.com / Admin@123
  - dealer@fooderp.com / Dealer@123
  - customer@fooderp.com / Customer@123
  - delivery@fooderp.com / Delivery@123
- The frontend includes login, registration, password reset, product management, inventory management, and order tracking.
