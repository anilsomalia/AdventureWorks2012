# AdventureWorks2012 Full-Stack Web Application

A complete full-stack web application built with **React** (frontend), **Node.js + Express** (backend), and **Microsoft SQL Server** using the AdventureWorks2012 database.

**Developed by: Anil Mani Acharya**

---

## 🎯 Features Implemented

This application implements a comprehensive **Customer-Facing Order & Product Management System** with the following modules:

### 🔐 1. Authentication Module
- ✅ **User Registration** - Sign up form with validation (username, password, confirm password)
- ✅ **User Login** - Secure login with JWT token authentication
- ✅ **Password Security** - Bcrypt hashing with 10 salt rounds
- ✅ **Protected Routes** - All pages require authentication
- ✅ **Role-Based Access** - Admin and Standard user roles

### 📊 2. Dashboard Module

**User Dashboard (Standard Role):**
- ✅ Total Products, Orders, and Revenue statistics
- ✅ Recent Orders table (last 5 orders)
- ✅ Low Stock Alert table
- ✅ Quick navigation to Products and Orders

**Admin Dashboard (Admin Role):**
- ✅ User statistics (Total users, Admin/Standard breakdown)
- ✅ Product statistics (Total, Active, Categories, Average Price)
- ✅ Total Inventory Value
- ✅ Monthly Revenue Chart (Last 6 months)
- ✅ Top 5 Customers by revenue
- ✅ Top 5 Selling Products
- ✅ Quick action buttons

### 📦 3. Product Catalogue & Inventory Module

**Product List Page:**
- ✅ **ProductID** - Unique identifier
- ✅ **Product Name** - Full product name
- ✅ **Product Category** - Main category
- ✅ **Product Subcategory** - Detailed subcategory
- ✅ **List Price** - Current selling price
- ✅ **Inventory / Stock Level** - Total quantity across all locations

**Search & Filter Options:**
- ✅ **Partial product name** - Search by text (e.g., contains "bike")
- ✅ **Category filter** - Filter by category name
- ✅ **Subcategory filter** - Filter by subcategory name
- ✅ **Clear Filters** button

**Product Details Page:**
- ✅ Complete product information
- ✅ **Product Description** - Detailed description
- ✅ **List Price** - Selling price
- ✅ **Safety Stock Level** - Minimum inventory threshold
- ✅ **Inventory by Location** - Stock breakdown by warehouse
- ✅ Additional details (Color, Size, Weight, Manufacturing days, etc.)

### 🛒 4. Order Management Module

**Order List Page:**
- ✅ **SalesOrderID** - Order identifier
- ✅ **OrderDate** - Date order was placed
- ✅ **Customer Name** - Full customer name
- ✅ **Total Order Amount** - Total due amount

**Filter Options:**
- ✅ **Date Range** - Filter by StartDate and EndDate
- ✅ **Minimum Total Amount** - Filter orders above certain value
- ✅ **Clear Filters** button

**Order Details Page:**
- ✅ Order header information (dates, status, customer)
- ✅ Shipping address
- ✅ **Order Line Details** - Line items table showing:
  - Product Name
  - Quantity (OrderQty)
  - Unit Price
  - Discount
  - Line Total
- ✅ Order summary (Subtotal, Tax, Freight, Total Due)

### 🎨 5. UI/UX Features
- ✅ **Professional Navigation Bar** with Dashboard, Products, Orders links
- ✅ **User Info Display** - Shows username and role
- ✅ **Logout Functionality** - Secure logout from navbar
- ✅ **Responsive Design** - Works on mobile, tablet, and desktop
- ✅ **Footer** - "Developed by: Anil Mani Acharya"
- ✅ **Loading States** - Spinners during data fetch
- ✅ **Error Handling** - User-friendly error messages
- ✅ **Click-to-View Details** - Click any row to see details
- ✅ **Beautiful Tailwind CSS Styling**

---

## 🎯 Implementation Choice: Customer Entity

### Why Customer-Facing Implementation?

This application implements a **Customer-Oriented E-Commerce/B2B Portal** focusing on the customer's interaction with products and orders. This choice was made because:

1. **Comprehensive Data Integration**
   - Spans multiple AdventureWorks schemas (Production, Sales, Person)
   - Demonstrates complex SQL joins across 13+ tables
   - Shows real-world business relationships

2. **Business Value**
   - Represents actual e-commerce/B2B portal functionality
   - Enables both operational (order management) and analytical (dashboard) capabilities
   - Provides actionable insights for business decisions

3. **Technical Demonstration**
   - Complex filtering and search capabilities
   - Role-based dashboards (User vs Admin)
   - Real-time inventory tracking
   - Revenue analytics and customer insights

4. **End-to-End Workflow**
   - User registration and authentication
   - Product discovery and inventory checking
   - Order history and tracking
   - Business intelligence dashboard

### Database Tables Used

**Custom Table:**
- `dbo.AppUsers` - User authentication and roles

**AdventureWorks2012 Tables:**
- `Production.Product` - Product information
- `Production.ProductCategory` - Product categories
- `Production.ProductSubcategory` - Product subcategories
- `Production.ProductInventory` - Inventory levels by location
- `Production.ProductDescription` - Product descriptions
- `Production.ProductModel` - Product models
- `Production.Location` - Warehouse locations
- `Sales.SalesOrderHeader` - Order headers
- `Sales.SalesOrderDetail` - Order line items
- `Sales.Customer` - Customer information
- `Person.Person` - Person details
- `Person.Address` - Addresses
- `Person.StateProvince` - State/Province information

---

## 📁 Project Structure

```
AdventureWorks2012/
├── database/
│   └── create-appusers-table.sql    # SQL script to create user authentication table
├── backend/
│   ├── config/
│   │   └── db.js                     # Database connection configuration
│   ├── controllers/
│   │   ├── authController.js         # Authentication logic
│   │   ├── productController.js      # Product operations
│   │   └── orderController.js        # Order operations
│   ├── middleware/
│   │   └── authMiddleware.js         # JWT authentication middleware
│   ├── routes/
│   │   ├── authRoutes.js             # Authentication routes
│   │   ├── productRoutes.js          # Product routes
│   │   └── orderRoutes.js            # Order routes
│   ├── utils/
│   │   ├── hash.js                   # Password hashing utilities
│   │   └── jwt.js                    # JWT token utilities
│   ├── .env.example                  # Environment variables template
│   ├── package.json                  # Backend dependencies
│   └── server.js                     # Express server entry point
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── LoginForm.jsx         # Login form component
    │   │   └── ProtectedRoute.jsx    # Route protection component
    │   ├── pages/
    │   │   ├── LoginPage.jsx         # Login page
    │   │   ├── DashboardPage.jsx     # Dashboard landing page
    │   │   ├── ProductListPage.jsx   # Product list with filters
    │   │   ├── ProductDetailsPage.jsx # Product details view
    │   │   ├── OrderListPage.jsx     # Order list with filters
    │   │   └── OrderDetailsPage.jsx  # Order details view
    │   ├── api.js                    # Axios API configuration
    │   ├── App.jsx                   # Main app with routing
    │   ├── main.jsx                  # React entry point
    │   └── styles.css                # Tailwind CSS styles
    ├── index.html                    # HTML template
    ├── package.json                  # Frontend dependencies
    ├── vite.config.js                # Vite configuration
    ├── tailwind.config.js            # Tailwind CSS configuration
    └── postcss.config.js             # PostCSS configuration
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** (v18 or higher) - [Download here](https://nodejs.org/)
- **Microsoft SQL Server 2022** (or compatible version)
- **SQL Server Management Studio (SSMS)** - For database management
- **AdventureWorks2012 Database** - Must be restored
- **npm** package manager (comes with Node.js)

### Step 1: Database Setup

1. **Restore AdventureWorks2012 Database**
   - Download AdventureWorks2012 backup file
   - Restore to your SQL Server instance using SSMS

2. **Enable TCP/IP Protocol**
   - Open SQL Server Configuration Manager
   - Navigate to SQL Server Network Configuration
   - Enable TCP/IP for your SQL Server instance
   - Set port to 1433
   - Restart SQL Server service

3. **Create SQL Login and Grant Permissions**

   Open SSMS and execute:
   ```sql
   -- Create SQL login
   CREATE LOGIN adventureworks_app WITH PASSWORD = 'App@2024Pass';
   
   -- Switch to AdventureWorks2012 database
   USE AdventureWorks2012;
   
   -- Create user for the login
   CREATE USER adventureworks_app FOR LOGIN adventureworks_app;
   
   -- Grant necessary permissions
   GRANT SELECT, INSERT, UPDATE ON SCHEMA::dbo TO adventureworks_app;
   GRANT SELECT ON SCHEMA::Production TO adventureworks_app;
   GRANT SELECT ON SCHEMA::Sales TO adventureworks_app;
   GRANT SELECT ON SCHEMA::Person TO adventureworks_app;
   ```

4. **Create AppUsers Table**

   Execute the SQL script:
   ```sql
   -- Run this in SSMS connected to AdventureWorks2012
   -- Or execute: database/create-appusers-table.sql
   
   USE AdventureWorks2012;
   GO
   
   CREATE TABLE dbo.AppUsers (
       UserID INT IDENTITY(1,1) PRIMARY KEY,
       Username NVARCHAR(50) UNIQUE NOT NULL,
       PasswordHash NVARCHAR(255) NOT NULL,
       Role NVARCHAR(20) NOT NULL DEFAULT 'Standard',
       CreatedDate DATETIME DEFAULT GETDATE()
   );
   GO
   ```

### Step 2: Backend Setup

1. **Navigate to backend directory:**
   ```powershell
   cd e:\AdventureWorks2012\backend
   ```

2. **Install dependencies:**
   ```powershell
   npm install
   ```

3. **Configure environment variables:**
   
   The `.env` file is already configured for:
   - Server: `"YourDBName"` (update to your server name if different)
   - Database: `AdventureWorks2012`
   - User: `adventureworks_app`
   - Password: `App@2024Pass`
   
   **If you need to modify**, edit `backend/.env`:
   ```env
   PORT=5000
   NODE_ENV=development
   
   # Database Configuration
   DB_SERVER=your_server_name
   DB_DATABASE=AdventureWorks2012
   DB_USER=adventureworks_app
   DB_PASSWORD=App@2024Pass
   
   # JWT Configuration
   JWT_SECRET=your_jwt_secret_key_here_change_in_production
   JWT_EXPIRES_IN=24h
   ```

4. **Start the backend server:**
   ```powershell
   npm start
   ```

   **Expected output:**
   ```
   ==================================================
   🚀 AdventureWorks2012 API Server
   ==================================================
   📡 Server running on: http://localhost:5000
   🌍 Environment: development
   💾 Database: AdventureWorks2012
   ==================================================
   ```

### Step 3: Frontend Setup

1. **Open a new PowerShell terminal and navigate to frontend directory:**
   ```powershell
   cd e:\AdventureWorks2012\frontend
   ```

2. **Install dependencies:**
   ```powershell
   npm install
   ```

3. **Start the development server:**
   ```powershell
   npm run dev
   ```

   **Expected output:**
   ```
   VITE v5.x.x  ready in xxx ms
   
   ➜  Local:   http://localhost:3000/
   ➜  Network: use --host to expose
   ```

4. **Access the application:**
   - Open your browser and navigate to: **http://localhost:3000**

---

## ▶️ Running the Application

### Method 1: Manual Startup (Recommended for Development)

**Terminal 1 - Backend:**
```powershell
cd e:\AdventureWorks2012\backend
npm start
```

**Terminal 2 - Frontend:**
```powershell
cd e:\AdventureWorks2012\frontend
npm run dev
```

### Method 2: Automated Startup (PowerShell)

Run both servers in separate windows automatically:
```powershell
# Start Backend Server
Start-Process powershell -ArgumentList "-NoExit", "-Command", "cd e:\AdventureWorks2012\backend; Write-Host 'Starting Backend Server...' -ForegroundColor Green; npm start"

# Start Frontend Server
Start-Process powershell -ArgumentList "-NoExit", "-Command", "cd e:\AdventureWorks2012\frontend; Write-Host 'Starting Frontend Server...' -ForegroundColor Cyan; npm run dev"
```

### Access Points

- **Frontend Application**: http://localhost:3000
- **Backend API**: http://localhost:5000
- **API Health Check**: http://localhost:5000/health
- **API Info**: http://localhost:5000/

---

## 🔐 Creating Your First User

### Option 1: Using the Registration Page (Easiest)

1. Navigate to http://localhost:3000
2. Click "Sign up here" link on the login page
3. Fill in the registration form:
   - Username: `admin`
   - Password: `admin123`
   - Confirm Password: `admin123`
4. Click "Sign Up"
5. You'll be redirected to login page
6. Login with your credentials

### Option 2: Using PowerShell (API Direct)

```powershell
$body = @{
    username = "admin"
    password = "admin123"
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:5000/api/auth/register" -Method POST -Body $body -ContentType "application/json"
```

### Option 3: Using SQL (Direct Database)

```sql
-- Note: Password is 'admin123' hashed with bcrypt
-- You should use the registration endpoint instead for proper hashing
INSERT INTO dbo.AppUsers (Username, PasswordHash, Role)
VALUES ('admin', '$2b$10$YourBcryptHashedPasswordHere', 'Admin');
```

**Recommended**: Use Option 1 or 2 for proper bcrypt password hashing.

---

## 📖 API Documentation

### Base URL
```
http://localhost:5000/api
```

### Authentication Endpoints

#### Register User
```http
POST /api/auth/register
Content-Type: application/json

Request Body:
{
  "username": "string (required, unique)",
  "password": "string (required, min 6 characters)"
}

Response (201 Created):
{
  "success": true,
  "message": "User registered successfully",
  "userId": 1
}
```

#### Login
```http
POST /api/auth/login
Content-Type: application/json

Request Body:
{
  "username": "string",
  "password": "string"
}

Response (200 OK):
{
  "success": true,
  "message": "Login successful",
  "username": "admin",
  "role": "Standard",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Dashboard Endpoints (Protected - Requires JWT Token)

#### Get User Dashboard
```http
GET /api/dashboard/user
Authorization: Bearer YOUR_JWT_TOKEN

Response (200 OK):
{
  "success": true,
  "data": {
    "totalProducts": 504,
    "totalOrders": 31465,
    "totalRevenue": 123456789.45,
    "recentOrders": [...],
    "lowStockProducts": [...]
  }
}
```

#### Get Admin Dashboard
```http
GET /api/dashboard/admin
Authorization: Bearer YOUR_JWT_TOKEN

Response (200 OK):
{
  "success": true,
  "data": {
    "users": {...},
    "productStats": {...},
    "orderStatsByMonth": [...],
    "topCustomers": [...],
    "topProducts": [...],
    "inventoryValue": 12345678.90
  }
}
```

### Product Endpoints (Protected - Requires JWT Token)

#### Get All Products
```http
GET /api/products?name=bike&category=Bikes&subcategory=Mountain
Authorization: Bearer YOUR_JWT_TOKEN

Query Parameters (all optional):
- name: string (partial match)
- category: string (partial match)
- subcategory: string (partial match)

Response (200 OK):
{
  "success": true,
  "count": 15,
  "data": [
    {
      "ProductID": 680,
      "Name": "HL Road Frame - Black, 58",
      "Category": "Bikes",
      "Subcategory": "Road Bikes",
      "ListPrice": 1431.50,
      "InventoryLevel": 315
    },
    ...
  ]
}
```

#### Get Product by ID
```http
GET /api/products/:id
Authorization: Bearer YOUR_JWT_TOKEN

Response (200 OK):
{
  "success": true,
  "data": {
    "ProductID": 680,
    "Name": "HL Road Frame - Black, 58",
    "ProductNumber": "FR-R92B-58",
    "Color": "Black",
    "ListPrice": 1431.50,
    "StandardCost": 868.63,
    "SafetyStockLevel": 500,
    "Description": "...",
    "Category": "Bikes",
    "Subcategory": "Road Bikes",
    "TotalInventory": 315,
    "InventoryByLocation": [...]
  }
}
```

### Order Endpoints (Protected - Requires JWT Token)

#### Get All Orders
```http
GET /api/orders?startDate=2011-01-01&endDate=2014-12-31&minTotal=100
Authorization: Bearer YOUR_JWT_TOKEN

Query Parameters (all optional):
- startDate: date (YYYY-MM-DD)
- endDate: date (YYYY-MM-DD)
- minTotal: number

Response (200 OK):
{
  "success": true,
  "count": 150,
  "data": [
    {
      "SalesOrderID": 43659,
      "OrderDate": "2011-05-31T00:00:00.000Z",
      "DueDate": "2011-06-12T00:00:00.000Z",
      "ShipDate": "2011-06-07T00:00:00.000Z",
      "Status": 5,
      "TotalAmount": 20565.6206,
      "CustomerName": "Gustavo Achong",
      "CustomerID": 29825
    },
    ...
  ]
}
```

#### Get Order by ID
```http
GET /api/orders/:id
Authorization: Bearer YOUR_JWT_TOKEN

Response (200 OK):
{
  "success": true,
  "data": {
    "header": {
      "SalesOrderID": 43659,
      "OrderDate": "2011-05-31T00:00:00.000Z",
      "CustomerName": "Gustavo Achong",
      "SubTotal": 20489.0134,
      "TaxAmt": 1971.5149,
      "Freight": 616.0984,
      "TotalDue": 23153.2339,
      "AddressLine1": "...",
      "City": "...",
      ...
    },
    "items": [
      {
        "SalesOrderDetailID": 110562,
        "ProductID": 762,
        "ProductName": "Road-650 Red, 44",
        "Quantity": 1,
        "UnitPrice": 782.99,
        "UnitPriceDiscount": 0.00,
        "LineTotal": 782.99
      },
      ...
    ],
    "itemCount": 12
  }
}
```

### Utility Endpoints

#### Health Check
```http
GET /health

Response (200 OK):
{
  "success": true,
  "message": "Server is running",
  "timestamp": "2025-11-20T10:30:00.000Z"
}
```

#### API Info
```http
GET /

Response (200 OK):
{
  "message": "AdventureWorks2012 API Server",
  "version": "1.0.0",
  "endpoints": {
    "auth": "/api/auth",
    "dashboard": "/api/dashboard",
    "products": "/api/products",
    "orders": "/api/orders",
    "health": "/health"
  }
}
```

---

## 🎨 Frontend Pages

### Public Pages
1. **Login Page** (`/`) 
   - User authentication
   - "Sign up here" link to registration

2. **Registration Page** (`/register`)
   - New user signup
   - Username, password, confirm password fields
   - Link back to login

### Protected Pages (Require Authentication)

3. **Dashboard** (`/dashboard`)
   - Role-based dashboard (User or Admin view)
   - Statistics cards
   - Recent orders/Top customers & products
   - Quick navigation buttons

4. **Product List** (`/products`)
   - Searchable product table
   - Filters: Name, Category, Subcategory
   - Click row to view details

5. **Product Details** (`/products/:id`)
   - Complete product information
   - Inventory breakdown by location
   - Back to products list button

6. **Order List** (`/orders`)
   - Searchable order table
   - Filters: Date range, Minimum total
   - Click row to view details

7. **Order Details** (`/orders/:id`)
   - Order header information
   - Customer and shipping details
   - Line items table
   - Order totals
   - Back to orders list button

### Navigation
- **Navbar**: Dashboard, Products, Orders, User info, Logout
- **Footer**: Developer credit (Anil Mani Acharya)

---

## 🛠️ Technology Stack

### Backend
- **Node.js v22.17.1** - JavaScript runtime
- **Express.js 4.18.2** - Web application framework
- **mssql 10.0.1** - Microsoft SQL Server driver (tedious)
- **bcrypt 5.1.1** - Password hashing
- **jsonwebtoken 9.0.2** - JWT authentication
- **dotenv 16.3.1** - Environment variable management
- **cors 2.8.5** - Cross-Origin Resource Sharing

### Frontend
- **React 18.2.0** - UI library
- **React Router v6** - Client-side routing
- **Axios 1.6.0** - HTTP client for API calls
- **Tailwind CSS 3.3.5** - Utility-first CSS framework
- **Vite 5.0.0** - Build tool and dev server
- **PostCSS** - CSS processing
- **Autoprefixer** - CSS vendor prefixing

### Database
- **Microsoft SQL Server 2022** - Relational database
- **AdventureWorks2012** - Microsoft sample database
- **TCP/IP Protocol** - Network communication (port 1433)
- **SQL Authentication** - Database authentication method

---

## 🔒 Security Features

✅ **Password Security**
- Bcrypt hashing with 10 salt rounds
- Passwords never stored in plain text
- Minimum 6 character requirement

✅ **Authentication**
- JWT-based token authentication
- 24-hour token expiration
- Token stored in browser localStorage
- Automatic token validation on API calls

✅ **Authorization**
- Protected API routes with middleware
- Role-based access control (Admin/Standard)
- Different dashboard views per role

✅ **SQL Injection Prevention**
- Parameterized SQL queries using mssql driver
- Input validation on all endpoints
- Prepared statements for all database operations

✅ **CORS Configuration**
- Enabled for frontend-backend communication
- Configured for http://localhost:3000

✅ **Error Handling**
- Global error handling middleware
- User-friendly error messages
- No sensitive information leaked in errors

---

## 🐛 Troubleshooting

### Backend Issues

**Problem: Backend won't connect to database**

Solution 1: Check SQL Server is running
```powershell
Get-Service MSSQLSERVER
# If stopped, start it:
Start-Service MSSQLSERVER
```

Solution 2: Verify TCP/IP is enabled
- Open SQL Server Configuration Manager
- Go to: SQL Server Network Configuration → Protocols for MSSQLSERVER
- Ensure TCP/IP is "Enabled"
- Restart SQL Server service

Solution 3: Test connection with sqlcmd
```powershell
sqlcmd -S "YourDBName" -U adventureworks_app -P App@2024Pass -d AdventureWorks2012 -Q "SELECT @@VERSION"
```

Solution 4: Check firewall
```powershell
# Allow SQL Server through firewall
New-NetFirewallRule -DisplayName "SQL Server" -Direction Inbound -Protocol TCP -LocalPort 1433 -Action Allow
```

**Problem: "Login failed for user 'adventureworks_app'"**

Solution: Re-create the SQL login
```sql
-- Drop existing if any
USE AdventureWorks2012;
DROP USER IF EXISTS adventureworks_app;
GO
USE master;
DROP LOGIN IF EXISTS adventureworks_app;
GO

-- Recreate
CREATE LOGIN adventureworks_app WITH PASSWORD = 'App@2024Pass';
USE AdventureWorks2012;
CREATE USER adventureworks_app FOR LOGIN adventureworks_app;
GRANT SELECT, INSERT, UPDATE ON SCHEMA::dbo TO adventureworks_app;
GRANT SELECT ON SCHEMA::Production TO adventureworks_app;
GRANT SELECT ON SCHEMA::Sales TO adventureworks_app;
GRANT SELECT ON SCHEMA::Person TO adventureworks_app;
```

**Problem: "Table 'dbo.AppUsers' does not exist"**

Solution: Run the table creation script
```powershell
sqlcmd -S "YourDBName" -U adventureworks_app -P App@2024Pass -d AdventureWorks2012 -i "e:\AdventureWorks2012\database\create-appusers-table.sql"
```

### Frontend Issues

**Problem: Frontend shows CORS errors**

Solution:
- Ensure backend server is running on port 5000
- Check `backend/server.js` has `app.use(cors())`
- Verify API base URL in `frontend/src/api.js` is `http://localhost:5000/api`

**Problem: "Network Error" when trying to login**

Solution:
1. Verify backend is running: http://localhost:5000/health
2. Check browser console for detailed error
3. Ensure no other application is using port 5000

**Problem: Login succeeds but redirects to login again**

Solution:
- Check browser localStorage for token
- Open DevTools → Application → Local Storage → http://localhost:3000
- Should see: `token`, `username`, `role`
- If missing, check API response in Network tab

### Authentication Issues

**Problem: Can't login after registration**

Solution 1: Verify user exists
```sql
SELECT * FROM AdventureWorks2012.dbo.AppUsers;
```

Solution 2: Check password hash
- Password should be bcrypt hash starting with `$2b$10$`
- If plain text, registration didn't work properly

**Problem: "Invalid credentials" error**

Solution:
- Ensure username and password are correct
- Passwords are case-sensitive
- Try registering a new user to test

### Port Conflicts

**Problem: "Port already in use" error**

Backend (5000):
```powershell
# Find process using port 5000
Get-Process -Id (Get-NetTCPConnection -LocalPort 5000 -ErrorAction SilentlyContinue).OwningProcess | Stop-Process -Force
```

Frontend (3000):
```powershell
# Find process using port 3000
Get-Process -Id (Get-NetTCPConnection -LocalPort 3000 -ErrorAction SilentlyContinue).OwningProcess | Stop-Process -Force
```

### Database Query Issues

**Problem: Dashboard shows "Failed to load dashboard data"**

Solution 1: Check backend console for SQL errors

Solution 2: Verify database permissions
```sql
-- Check user permissions
USE AdventureWorks2012;
SELECT 
    dp.name AS UserName,
    o.name AS ObjectName,
    p.permission_name,
    p.state_desc
FROM sys.database_permissions p
JOIN sys.database_principals dp ON p.grantee_principal_id = dp.principal_id
JOIN sys.objects o ON p.major_id = o.object_id
WHERE dp.name = 'adventureworks_app';
```

Solution 3: Test dashboard query manually
```sql
-- Test user dashboard query
SELECT 
    COUNT(*) AS TotalProducts
FROM Production.Product
WHERE SellEndDate IS NULL OR SellEndDate > GETDATE();
```

---

## 📝 Additional Notes

### Default Test Credentials

After registration, use these credentials to test:

**Username:** Your registered username (e.g., `admin`)  
**Password:** Your registered password (e.g., `admin123`)

To create an admin user with SQL:
```sql
-- Note: Use the registration page instead for proper bcrypt hashing
-- This is for reference only
INSERT INTO dbo.AppUsers (Username, PasswordHash, Role)
VALUES ('adminuser', '$2b$10$...your_bcrypt_hash...', 'Admin');
```

**To change a user to Admin role:**
```sql
UPDATE dbo.AppUsers
SET Role = 'Admin'
WHERE Username = 'admin';
```

### Project Highlights

🎯 **Full-Stack Integration**
- Seamless communication between React frontend and Express backend
- RESTful API design with proper HTTP methods and status codes
- JWT authentication across all protected routes

🗄️ **Complex Database Queries**
- Multi-table joins spanning 3+ schemas
- Aggregation functions for statistics
- Subqueries for inventory calculations
- Efficient indexing on frequently queried columns

🎨 **Modern UI/UX**
- Responsive design works on all screen sizes
- Loading states for better user experience
- Error handling with user-friendly messages
- Intuitive navigation and search functionality

🔐 **Enterprise Security**
- Industry-standard bcrypt password hashing
- JWT token with expiration
- SQL injection prevention through parameterized queries
- Role-based access control

### Performance Considerations

- **Database Connection Pooling**: mssql driver manages connection pool
- **Frontend Optimization**: React memoization and lazy loading
- **API Response Caching**: Browser caches with appropriate headers
- **Indexed Queries**: Leverages AdventureWorks built-in indexes

### Extensibility

This application can be extended with:
- ✨ Shopping cart functionality
- ✨ Order placement capabilities
- ✨ Email notifications
- ✨ Export to CSV/PDF
- ✨ Advanced analytics and charts
- ✨ User profile management
- ✨ Multi-language support
- ✨ Dark mode theme

---

## 📚 Additional Resources

- [AdventureWorks Sample Databases](https://docs.microsoft.com/en-us/sql/samples/adventureworks-install-configure)
- [Express.js Documentation](https://expressjs.com/)
- [React Documentation](https://react.dev/)
- [SQL Server Node.js Driver (mssql)](https://github.com/tediousjs/node-mssql)
- [Tailwind CSS Documentation](https://tailwindcss.com/)
- [JWT.io - JWT Debugger](https://jwt.io/)
- [bcrypt Package](https://www.npmjs.com/package/bcrypt)

---

## 📞 Support & Contact

For issues, questions, or contributions:

1. **Check Troubleshooting Section** - Most common issues are covered
2. **Review Browser Console** - Check for JavaScript errors
3. **Check Backend Logs** - Terminal running backend shows detailed errors
4. **Verify Prerequisites** - Ensure all required software is installed
5. **Test Database Connection** - Use sqlcmd to verify connectivity

---

## 📄 License

This project is for educational and demonstration purposes, utilizing Microsoft's AdventureWorks2012 sample database.

**AdventureWorks Database**: Copyright © Microsoft Corporation  
**Application Code**: Available for educational use

---

## 🙏 Acknowledgments

- **Microsoft** - For the comprehensive AdventureWorks2012 sample database
- **React Team** - For the excellent frontend library
- **Express.js Community** - For the robust backend framework
- **Tailwind CSS** - For the beautiful utility-first CSS framework

---

## 📊 Project Statistics

- **Total Files**: 30+
- **Backend Endpoints**: 10
- **Frontend Pages**: 7
- **Database Tables Used**: 13
- **Lines of Code**: ~3,500
- **Development Time**: Complete full-stack implementation
- **Supported Browsers**: Chrome, Firefox, Edge, Safari

---

**Developed by: Anil Mani Acharya**  
**Project**: AdventureWorks2012 Full-Stack Web Application  
**Date**: November 2025  
**Version**: 1.0.0

---

