# MERN E-Commerce Backend API

Production-ready Node.js, Express, and MongoDB (Mongoose) REST API featuring JWT authentication, role-based access control (Admin/User), Product filtering, Order management, CORS configuration, and global error handling.

## Project Structure

```text
mern-ecommerce-backend/
├── config/
│   └── db.js                   # Mongoose MongoDB connection
├── controllers/
│   ├── authController.js       # Register & Login logic with JWT
│   ├── orderController.js      # Create order, get user orders, admin status update
│   └── productController.js    # CRUD + category & maxPrice query filtering
├── middleware/
│   ├── authMiddleware.js       # JWT protect & role-based authorizeRoles (403)
│   └── errorMiddleware.js      # Global JSON error handler & 404 handler
├── models/
│   ├── Order.js                # Order schema with userId ref, items, totalAmount, status
│   ├── Product.js              # Product schema
│   └── User.js                 # User schema with bcrypt password hashing
├── postman/
│   └── MERN_Ecommerce_API.postman_collection.json
├── routes/
│   ├── authRoutes.js
│   ├── orderRoutes.js
│   └── productRoutes.js
├── .env.example
├── .gitignore
├── package.json
└── server.js
```

## Quick Local Setup

1. Install dependencies:
   ```bash
   npm install
   ```
2. Create a `.env` file from `.env.example`:
   ```bash
   cp .env.example .env
   ```
   Fill in your MongoDB Atlas `MONGO_URI`, `JWT_SECRET`, and `CLIENT_URL` (your Netlify URL).
3. Start development server:
   ```bash
   npm run dev
   ```

## Deploy to Render.com (Free Tier)

1. Push this folder to a GitHub repository.
2. Log in to [Render.com](https://render.com) -> **New +** -> **Web Service**.
3. Connect your GitHub repo and configure:
   - **Runtime:** `Node`
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
4. Under **Environment Variables**, add:
   - `MONGO_URI`: your MongoDB Atlas connection string
   - `JWT_SECRET`: your secret key
   - `JWT_EXPIRES_IN`: `7d`
   - `CLIENT_URL`: your Netlify frontend URL (e.g. `https://your-app.netlify.app`)
   - `NODE_ENV`: `production`
5. Click **Deploy Web Service**. Once live, copy your Render URL (e.g. `https://your-api.onrender.com`) and set it as `baseUrl` in the included Postman collection.
