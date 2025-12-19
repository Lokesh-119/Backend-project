# Postman Testing Guide - Step by Step

## 📋 Prerequisites
- Server must be running (`node server.js`)
- MongoDB must be running
- Postman installed

---

## 🔐 STEP 1: User Signup

**Purpose:** Create a regular user account

1. **Method:** `POST`
2. **URL:** `http://localhost:3000/api/auth/signup`
3. **Headers:** None required
4. **Body:**
   - Click **Body** tab
   - Select **raw**
   - Choose **JSON** from dropdown
   - Enter:
   ```json
   {
     "name": "John Doe",
     "email": "john@example.com",
     "password": "password123",
     "role": "user"
   }
   ```
5. **Click Send**
6. **Expected Response:**
   ```json
   {
     "message": "User created successfully",
     "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
     "user": {
       "id": "...",
       "name": "John Doe",
       "email": "john@example.com",
       "role": "user"
     }
   }
   ```
7. **⚠️ IMPORTANT:** Copy the `token` value - you'll need it for product viewing

---

## 👤 STEP 2: Admin Signup

**Purpose:** Create an admin account (can do CRUD operations)

1. **Method:** `POST`
2. **URL:** `http://localhost:3000/api/auth/signup`
3. **Headers:** None required
4. **Body:**
   - Click **Body** tab
   - Select **raw**
   - Choose **JSON** from dropdown
   - Enter:
   ```json
   {
     "name": "Admin User",
     "email": "admin@example.com",
     "password": "admin123",
     "role": "admin"
   }
   ```
5. **Click Send**
6. **Expected Response:**
   ```json
   {
     "message": "User created successfully",
     "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
     "user": {
       "id": "...",
       "name": "Admin User",
       "email": "admin@example.com",
       "role": "admin"
     }
   }
   ```
7. **⚠️ IMPORTANT:** Copy the `token` value - you'll need it for CRUD operations

---

## 🔑 STEP 3: User Signin (Login)

**Purpose:** Login with existing user credentials

1. **Method:** `POST`
2. **URL:** `http://localhost:3000/api/auth/signin`
3. **Headers:** None required
4. **Body:**
   - Click **Body** tab
   - Select **raw**
   - Choose **JSON** from dropdown
   - Enter:
   ```json
   {
     "email": "john@example.com",
     "password": "password123"
   }
   ```
5. **Click Send**
6. **Expected Response:**
   ```json
   {
     "message": "Login successful",
     "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
     "user": {
       "id": "...",
       "name": "John Doe",
       "email": "john@example.com",
       "role": "user"
     }
   }
   ```
7. **⚠️ IMPORTANT:** Copy the `token` value

---

## 👨‍💼 STEP 4: Admin Signin (Login)

**Purpose:** Login with admin credentials

1. **Method:** `POST`
2. **URL:** `http://localhost:3000/api/auth/signin`
3. **Headers:** None required
4. **Body:**
   - Click **Body** tab
   - Select **raw**
   - Choose **JSON** from dropdown
   - Enter:
   ```json
   {
     "email": "admin@example.com",
     "password": "admin123"
   }
   ```
5. **Click Send**
6. **Expected Response:**
   ```json
   {
     "message": "Login successful",
     "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
     "user": {
       "id": "...",
       "name": "Admin User",
       "email": "admin@example.com",
       "role": "admin"
     }
   }
   ```
7. **⚠️ IMPORTANT:** Copy the `token` value - you'll need it for CRUD operations

---

## 📦 STEP 5: View All Products (User & Admin)

**Purpose:** Get list of all products (requires authentication)

1. **Method:** `GET`
2. **URL:** `http://localhost:3000/api/products`
3. **Headers:**
   - Key: `Authorization`
   - Value: `Bearer YOUR_USER_TOKEN_HERE`
   - Replace `YOUR_USER_TOKEN_HERE` with the token from Step 1 or Step 3
4. **Body:** None
5. **Click Send**
6. **Expected Response:**
   ```json
   {
     "message": "Products retrieved successfully",
     "count": 0,
     "products": []
   }
   ```
   (Will be empty initially, until you create products)

---

## 📦 STEP 6: View Single Product (User & Admin)

**Purpose:** Get details of a specific product

1. **Method:** `GET`
2. **URL:** `http://localhost:3000/api/products/PRODUCT_ID`
   - Replace `PRODUCT_ID` with actual product ID from Step 7
3. **Headers:**
   - Key: `Authorization`
   - Value: `Bearer YOUR_USER_TOKEN_HERE`
4. **Body:** None
5. **Click Send**
6. **Expected Response:**
   ```json
   {
     "message": "Product retrieved successfully",
     "product": {
       "_id": "...",
       "name": "Laptop",
       "description": "High-performance laptop",
       "price": 1299.99,
       "createdAt": "...",
       "updatedAt": "..."
     }
   }
   ```

---

## ➕ STEP 7: Create Product (Admin Only - CREATE)

**Purpose:** Add a new product (only admin can do this)

1. **Method:** `POST`
2. **URL:** `http://localhost:3000/api/products`
3. **Headers:**
   - Key: `Authorization`
   - Value: `Bearer YOUR_ADMIN_TOKEN_HERE`
   - Replace `YOUR_ADMIN_TOKEN_HERE` with the admin token from Step 2 or Step 4
4. **Body:**
   - Click **Body** tab
   - Select **raw**
   - Choose **JSON** from dropdown
   - Enter:
   ```json
   {
     "name": "Laptop",
     "description": "High-performance laptop for work and gaming",
     "price": 1299.99
   }
   ```
5. **Click Send**
6. **Expected Response:**
   ```json
   {
     "message": "Product created successfully",
     "product": {
       "_id": "65a1b2c3d4e5f6g7h8i9j0k1",
       "name": "Laptop",
       "description": "High-performance laptop for work and gaming",
       "price": 1299.99,
       "createdAt": "2024-01-15T10:30:00.000Z",
       "updatedAt": "2024-01-15T10:30:00.000Z"
     }
   }
   ```
7. **⚠️ IMPORTANT:** Copy the `_id` value - you'll need it for update/delete operations

---

## ✏️ STEP 8: Update Product (Admin Only - UPDATE)

**Purpose:** Modify an existing product (only admin can do this)

1. **Method:** `PUT`
2. **URL:** `http://localhost:3000/api/products/PRODUCT_ID`
   - Replace `PRODUCT_ID` with the `_id` from Step 7
3. **Headers:**
   - Key: `Authorization`
   - Value: `Bearer YOUR_ADMIN_TOKEN_HERE`
4. **Body:**
   - Click **Body** tab
   - Select **raw**
   - Choose **JSON** from dropdown
   - Enter (you can update any or all fields):
   ```json
   {
     "name": "Updated Laptop",
     "description": "Updated description - Premium laptop",
     "price": 1199.99
   }
   ```
   - **Note:** You can also update only specific fields:
   ```json
   {
     "price": 1099.99
   }
   ```
5. **Click Send**
6. **Expected Response:**
   ```json
   {
     "message": "Product updated successfully",
     "product": {
       "_id": "65a1b2c3d4e5f6g7h8i9j0k1",
       "name": "Updated Laptop",
       "description": "Updated description - Premium laptop",
       "price": 1199.99,
       "createdAt": "...",
       "updatedAt": "..."
     }
   }
   ```

---

## 🗑️ STEP 9: Delete Product (Admin Only - DELETE)

**Purpose:** Remove a product (only admin can do this)

1. **Method:** `DELETE`
2. **URL:** `http://localhost:3000/api/products/PRODUCT_ID`
   - Replace `PRODUCT_ID` with the `_id` from Step 7
3. **Headers:**
   - Key: `Authorization`
   - Value: `Bearer YOUR_ADMIN_TOKEN_HERE`
4. **Body:** None
5. **Click Send**
6. **Expected Response:**
   ```json
   {
     "message": "Product deleted successfully",
     "product": {
       "_id": "65a1b2c3d4e5f6g7h8i9j0k1",
       "name": "Updated Laptop",
       "description": "Updated description - Premium laptop",
       "price": 1199.99
     }
   }
   ```

---

## 📝 Quick Reference Table

| Operation | Method | URL | Auth Required | Admin Only | Token Type |
|-----------|--------|-----|---------------|------------|------------|
| User Signup | POST | `/api/auth/signup` | ❌ | ❌ | - |
| Admin Signup | POST | `/api/auth/signup` | ❌ | ❌ | - |
| User Signin | POST | `/api/auth/signin` | ❌ | ❌ | - |
| Admin Signin | POST | `/api/auth/signin` | ❌ | ❌ | - |
| View All Products | GET | `/api/products` | ✅ | ❌ | User/Admin |
| View Single Product | GET | `/api/products/:id` | ✅ | ❌ | User/Admin |
| Create Product | POST | `/api/products` | ✅ | ✅ | Admin |
| Update Product | PUT | `/api/products/:id` | ✅ | ✅ | Admin |
| Delete Product | DELETE | `/api/products/:id` | ✅ | ✅ | Admin |

---

## 🔧 Postman Tips

### Using Environment Variables in Postman

1. Click **Environments** (left sidebar)
2. Click **+** to create new environment
3. Add variables:
   - `base_url` = `http://localhost:3000`
   - `user_token` = (paste after signup/signin)
   - `admin_token` = (paste after admin signup/signin)
   - `product_id` = (paste after creating product)
4. Select your environment from dropdown
5. Use in URLs: `{{base_url}}/api/products`
6. Use in Headers: `Bearer {{admin_token}}`

### Testing Flow Summary

1. ✅ **Signup as User** → Get user token
2. ✅ **Signup as Admin** → Get admin token
3. ✅ **Signin (optional)** → Get fresh token
4. ✅ **View Products** (with user token) - Should be empty initially
5. ✅ **Create Product** (with admin token) - Get product ID
6. ✅ **View All Products** (with user token) - Should show created product
7. ✅ **View Single Product** (with user token) - Get product details
8. ✅ **Update Product** (with admin token) - Modify product
9. ✅ **Delete Product** (with admin token) - Remove product

---

## ❌ Common Errors

### 401 Unauthorized
- **Cause:** Missing or invalid token
- **Solution:** Check Authorization header format: `Bearer YOUR_TOKEN`

### 403 Forbidden
- **Cause:** User doesn't have admin role
- **Solution:** Use admin token for CRUD operations

### 404 Not Found
- **Cause:** Product ID doesn't exist
- **Solution:** Check product ID is correct

### 400 Bad Request
- **Cause:** Missing required fields or invalid data
- **Solution:** Check request body has all required fields (name, description, price)

---

## ✅ Success Checklist

- [ ] User signup works
- [ ] Admin signup works
- [ ] User signin works
- [ ] Admin signin works
- [ ] User can view all products
- [ ] User can view single product
- [ ] Admin can create product
- [ ] Admin can update product
- [ ] Admin can delete product
- [ ] Regular user cannot create/update/delete (403 error)

---

**Happy Testing! 🚀**

