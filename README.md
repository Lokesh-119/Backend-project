# Ecommerce Backend API

A RESTful API for an ecommerce application with user authentication, admin access, and product management.

## Features

- User signup and signin with JWT authentication
- Admin role-based access control
- Product CRUD operations (Admin only)
- Product viewing (Authenticated users)
- Secure password hashing with bcrypt

## Tech Stack

- Node.js
- Express.js
- MongoDB with Mongoose
- JWT (JSON Web Tokens)
- bcryptjs

## Project Structure

```
├── config/
│   └── database.js              # MongoDB connection
├── models/
│   ├── user.js                  # User model
│   └── product.js               # Product model
├── controllers/
│   ├── authController.js        # Authentication logic
│   └── productController.js     # Product CRUD logic
├── middleware/
│   ├── authMiddleware.js        # JWT authentication middleware
│   └── adminMiddleware.js       # Admin authorization middleware
├── routes/
│   ├── authRoutes.js            # Authentication routes
│   └── productRoutes.js         # Product routes
├── docs/
│   └── swagger.js               # Swagger documentation
├── server.js                    # Server entry point
├── .env                         # Environment variables
└── package.json                 # Dependencies
```

## Setup Instructions

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Configure Environment Variables**
   Create a `.env` file in the root directory:
   ```
   PORT=3000
   MONGODB_URI=mongodb://localhost:27017/ecommerce
   JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
   ```

3. **Start MongoDB**
   Make sure MongoDB is running on your system.

4. **Start the Server**
   ```bash
   npm start
   ```

   The server will run on `http://localhost:3000`

## API Endpoints

### Authentication Routes

#### 1. User Signup
- **URL:** `POST /api/auth/signup`
- **Body:**
  ```json
  {
    "name": "John Doe",
    "email": "john@example.com",
    "password": "password123",
    "role": "user"  // Optional: "user" or "admin"
  }
  ```
- **Response:**
  ```json
  {
    "message": "User created successfully",
    "token": "jwt_token_here",
    "user": {
      "id": "user_id",
      "name": "John Doe",
      "email": "john@example.com",
      "role": "user"
    }
  }
  ```

#### 2. User Signin
- **URL:** `POST /api/auth/signin`
- **Body:**
  ```json
  {
    "email": "john@example.com",
    "password": "password123"
  }
  ```
- **Response:**
  ```json
  {
    "message": "Login successful",
    "token": "jwt_token_here",
    "user": {
      "id": "user_id",
      "name": "John Doe",
      "email": "john@example.com",
      "role": "user"
    }
  }
  ```

### Product Routes

#### 3. Get All Products (User & Admin)
- **URL:** `GET /api/products`
- **Headers:** `Authorization: Bearer <token>`
- **Response:**
  ```json
  {
    "message": "Products retrieved successfully",
    "count": 2,
    "products": [
      {
        "_id": "product_id",
        "name": "Product Name",
        "description": "Product Description",
        "price": 99.99,
        "createdAt": "2024-01-01T00:00:00.000Z",
        "updatedAt": "2024-01-01T00:00:00.000Z"
      }
    ]
  }
  ```

#### 4. Get Product by ID (User & Admin)
- **URL:** `GET /api/products/:id`
- **Headers:** `Authorization: Bearer <token>`
- **Response:**
  ```json
  {
    "message": "Product retrieved successfully",
    "product": {
      "_id": "product_id",
      "name": "Product Name",
      "description": "Product Description",
      "price": 99.99
    }
  }
  ```

#### 5. Create Product (Admin Only)
- **URL:** `POST /api/products`
- **Headers:** `Authorization: Bearer <admin_token>`
- **Body:**
  ```json
  {
    "name": "New Product",
    "description": "Product description here",
    "price": 149.99
  }
  ```
- **Response:**
  ```json
  {
    "message": "Product created successfully",
    "product": {
      "_id": "product_id",
      "name": "New Product",
      "description": "Product description here",
      "price": 149.99
    }
  }
  ```

#### 6. Update Product (Admin Only)
- **URL:** `PUT /api/products/:id`
- **Headers:** `Authorization: Bearer <admin_token>`
- **Body:**
  ```json
  {
    "name": "Updated Product Name",
    "description": "Updated description",
    "price": 199.99
  }
  ```
- **Response:**
  ```json
  {
    "message": "Product updated successfully",
    "product": {
      "_id": "product_id",
      "name": "Updated Product Name",
      "description": "Updated description",
      "price": 199.99
    }
  }
  ```

#### 7. Delete Product (Admin Only)
- **URL:** `DELETE /api/products/:id`
- **Headers:** `Authorization: Bearer <admin_token>`
- **Response:**
  ```json
  {
    "message": "Product deleted successfully",
    "product": {
      "_id": "product_id",
      "name": "Product Name",
      "description": "Product Description",
      "price": 99.99
    }
  }
  ```

## Testing with Postman

### Step 1: Create a User Account

1. Open Postman
2. Create a new request
3. Set method to **POST**
4. URL: `http://localhost:3000/api/auth/signup`
5. Go to **Body** tab → Select **raw** → Choose **JSON**
6. Enter:
   ```json
   {
     "name": "John Doe",
     "email": "john@example.com",
     "password": "password123",
     "role": "user"
   }
   ```
7. Click **Send**
8. Copy the `token` from the response

### Step 2: Create an Admin Account

1. Create a new request
2. Set method to **POST**
3. URL: `http://localhost:3000/api/auth/signup`
4. Go to **Body** tab → Select **raw** → Choose **JSON**
5. Enter:
   ```json
   {
     "name": "Admin User",
     "email": "admin@example.com",
     "password": "admin123",
     "role": "admin"
   }
   ```
6. Click **Send**
7. Copy the `token` from the response (this is your admin token)

### Step 3: User Signin (Alternative)

1. Create a new request
2. Set method to **POST**
3. URL: `http://localhost:3000/api/auth/signin`
4. Go to **Body** tab → Select **raw** → Choose **JSON**
5. Enter:
   ```json
   {
     "email": "john@example.com",
     "password": "password123"
   }
   ```
6. Click **Send**
7. Copy the `token` from the response

### Step 4: View Products (As User)

1. Create a new request
2. Set method to **GET**
3. URL: `http://localhost:3000/api/products`
4. Go to **Headers** tab
5. Add header:
   - Key: `Authorization`
   - Value: `Bearer <your_user_token>`
6. Click **Send**

### Step 5: Create Product (As Admin)

1. Create a new request
2. Set method to **POST**
3. URL: `http://localhost:3000/api/products`
4. Go to **Headers** tab
5. Add header:
   - Key: `Authorization`
   - Value: `Bearer <your_admin_token>`
6. Go to **Body** tab → Select **raw** → Choose **JSON**
7. Enter:
   ```json
   {
     "name": "Laptop",
     "description": "High-performance laptop for work and gaming",
     "price": 1299.99
   }
   ```
8. Click **Send**

### Step 6: Update Product (As Admin)

1. Create a new request
2. Set method to **PUT**
3. URL: `http://localhost:3000/api/products/<product_id>`
   - Replace `<product_id>` with the actual product ID from Step 5
4. Go to **Headers** tab
5. Add header:
   - Key: `Authorization`
   - Value: `Bearer <your_admin_token>`
6. Go to **Body** tab → Select **raw** → Choose **JSON**
7. Enter:
   ```json
   {
     "name": "Updated Laptop",
     "description": "Updated description",
     "price": 1199.99
   }
   ```
8. Click **Send**

### Step 7: Get Single Product (As User)

1. Create a new request
2. Set method to **GET**
3. URL: `http://localhost:3000/api/products/<product_id>`
   - Replace `<product_id>` with the actual product ID
4. Go to **Headers** tab
5. Add header:
   - Key: `Authorization`
   - Value: `Bearer <your_user_token>`
6. Click **Send**

### Step 8: Delete Product (As Admin)

1. Create a new request
2. Set method to **DELETE**
3. URL: `http://localhost:3000/api/products/<product_id>`
   - Replace `<product_id>` with the actual product ID
4. Go to **Headers** tab
5. Add header:
   - Key: `Authorization`
   - Value: `Bearer <your_admin_token>`
6. Click **Send**

## Postman Collection Setup Tips

### Using Postman Environment Variables

1. Create a new Environment in Postman
2. Add variables:
   - `base_url`: `http://localhost:3000`
   - `user_token`: (will be set after signup/signin)
   - `admin_token`: (will be set after admin signup/signin)
   - `product_id`: (will be set after creating a product)

3. Use variables in URLs:
   - `{{base_url}}/api/auth/signup`
   - `{{base_url}}/api/products`

4. Use variables in headers:
   - `Bearer {{user_token}}`
   - `Bearer {{admin_token}}`

### Testing Flow Summary

1. ✅ Signup as regular user → Get user token
2. ✅ Signup as admin → Get admin token
3. ✅ Signin (optional) → Get token
4. ✅ View all products (with user token)
5. ✅ Create product (with admin token)
6. ✅ View single product (with user token)
7. ✅ Update product (with admin token)
8. ✅ Delete product (with admin token)

## Error Responses

- **400 Bad Request:** Missing required fields or invalid data
- **401 Unauthorized:** No token provided or invalid token
- **403 Forbidden:** User doesn't have admin privileges
- **404 Not Found:** Resource not found
- **500 Internal Server Error:** Server error

## Notes

- JWT tokens expire after 7 days
- Passwords are hashed using bcrypt
- All product routes require authentication
- Only admin users can create, update, or delete products
- Regular users can only view products

#   B a c k e n d - p r o j e c t  
 