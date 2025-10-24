# 🚀 E-commerce Backend API - Node.js Server

Welcome to the backend of our MERN e-commerce platform! This Express.js server provides a robust, scalable API that powers our entire e-commerce ecosystem with secure authentication, payment processing, and comprehensive data management.

## ✨ What This Server Provides

This isn't just a simple API - it's a **complete e-commerce backend** that includes:

### 🔐 **Authentication & Security**
- **JWT Authentication**: Secure user sessions with HTTP-only cookies
- **Password Security**: Bcrypt hashing for all user passwords
- **Role-based Access**: Separate permissions for customers and admins
- **Middleware Protection**: Secure routes and data validation
- **CORS Configuration**: Safe cross-origin resource sharing

### 🛒 **E-commerce Core Features**
- **Product Management**: Complete CRUD operations for inventory
- **Shopping Cart**: Persistent cart functionality with user sessions
- **Order Processing**: Full order lifecycle management
- **Payment Integration**: PayPal payment processing
- **User Management**: Customer and admin account handling
- **Review System**: Product reviews and ratings
- **Search & Filtering**: Advanced product search capabilities

### 📊 **Data Management**
- **MongoDB Integration**: Scalable NoSQL database
- **Mongoose ODM**: Elegant MongoDB object modeling
- **Data Validation**: Comprehensive input validation
- **Image Storage**: Cloudinary integration for media management
- **Address Management**: User shipping address handling

## 🚀 Quick Start

### Prerequisites
- Node.js (v16 or higher)
- MongoDB (local or cloud instance)
- npm or yarn package manager
- Cloudinary account (for image storage)
- PayPal developer account

### Installation

1. **Navigate to the server directory**
   ```bash
   cd server
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Environment Setup**
   Create a `.env` file in the server directory:
   ```env
   # Database
   MONGODB_URI=mongodb://localhost:27017/ecommerce
   # or for MongoDB Atlas: mongodb+srv://username:password@cluster.mongodb.net/ecommerce
   
   # JWT Secret
   JWT_SECRET=your_super_secure_jwt_secret_key_here
   
   # Cloudinary (Image Storage)
   CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
   CLOUDINARY_API_KEY=your_cloudinary_api_key
   CLOUDINARY_API_SECRET=your_cloudinary_api_secret
   
   # PayPal Configuration
   PAYPAL_CLIENT_ID=your_paypal_client_id
   PAYPAL_CLIENT_SECRET=your_paypal_client_secret
   PAYPAL_MODE=sandbox  # or 'live' for production
   
   # Server Configuration
   PORT=5000
   NODE_ENV=development
   ```

4. **Start the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

5. **Verify the server is running**
   Visit `http://localhost:5000` to see the API status

## 🛠️ Technology Stack

### Core Technologies
- **Node.js** - JavaScript runtime environment
- **Express.js** - Fast, unopinionated web framework
- **MongoDB** - NoSQL database for flexible data storage
- **Mongoose** - Elegant MongoDB object modeling

### Authentication & Security
- **JWT (JSON Web Tokens)** - Secure user authentication
- **Bcrypt** - Password hashing and verification
- **Cookie Parser** - HTTP cookie parsing middleware
- **CORS** - Cross-Origin Resource Sharing configuration

### External Services
- **Cloudinary** - Image storage and optimization
- **PayPal SDK** - Payment processing integration
- **Multer** - File upload handling

### Development Tools
- **Nodemon** - Automatic server restart during development
- **Dotenv** - Environment variable management

## 📁 Project Structure

```
server/
├── 📁 controllers/              # Business logic and request handling
│   ├── 📁 admin/                # Admin-specific controllers
│   │   ├── order-controller.js  # Admin order management
│   │   └── products-controller.js # Admin product management
│   ├── 📁 auth/                 # Authentication controllers
│   │   └── auth-controller.js   # Login, register, logout
│   ├── 📁 common/               # Shared controllers
│   │   └── feature-controller.js # Feature management
│   └── 📁 shop/                 # Customer-facing controllers
│       ├── address-controller.js # Address management
│       ├── cart-controller.js   # Shopping cart operations
│       ├── order-controller.js  # Customer order handling
│       ├── product-review-controller.js # Review system
│       ├── products-controller.js # Product catalog
│       └── search-controller.js # Search functionality
├── 📁 models/                   # MongoDB schemas
│   ├── Address.js              # User address schema
│   ├── Cart.js                 # Shopping cart schema
│   ├── Feature.js              # Feature images schema
│   ├── Order.js                # Order schema
│   ├── Product.js              # Product schema
│   ├── Review.js               # Review schema
│   └── User.js                 # User schema
├── 📁 routes/                   # API route definitions
│   ├── 📁 admin/                # Admin routes
│   ├── 📁 auth/                 # Authentication routes
│   ├── 📁 common/               # Shared routes
│   └── 📁 shop/                 # Customer routes
├── 📁 helpers/                  # Utility functions
│   ├── cloudinary.js           # Image upload helper
│   └── paypal.js               # PayPal integration helper
├── 📄 server.js                 # Main server file
└── 📄 package.json             # Dependencies and scripts
```

## 🔌 API Endpoints

### 🔐 Authentication Routes
```
POST   /api/auth/register        # User registration
POST   /api/auth/login           # User login
POST   /api/auth/logout          # User logout
```

### 🛒 Shop Routes (Customer)
```
# Products
GET    /api/shop/products        # Get all products
GET    /api/shop/products/:id    # Get product details
GET    /api/shop/search          # Search products

# Cart
GET    /api/shop/cart            # Get user cart
POST   /api/shop/cart            # Add item to cart
PUT    /api/shop/cart            # Update cart item
DELETE /api/shop/cart            # Remove from cart

# Orders
POST   /api/shop/order           # Create new order
GET    /api/shop/order           # Get user orders
GET    /api/shop/order/:id       # Get order details

# Address
GET    /api/shop/address         # Get user addresses
POST   /api/shop/address         # Add new address
PUT    /api/shop/address/:id     # Update address
DELETE /api/shop/address/:id     # Delete address

# Reviews
GET    /api/shop/review/:productId # Get product reviews
POST   /api/shop/review           # Add product review
```

### 👨‍💼 Admin Routes
```
# Products
GET    /api/admin/products       # Get all products
POST   /api/admin/products       # Create product
PUT    /api/admin/products/:id   # Update product
DELETE /api/admin/products/:id   # Delete product

# Orders
GET    /api/admin/orders         # Get all orders
PUT    /api/admin/orders/:id     # Update order status
```

### 🎨 Common Routes
```
# Features
GET    /api/common/feature       # Get feature images
POST   /api/common/feature       # Add feature image
DELETE /api/common/feature/:id   # Delete feature image
```

## 📊 Database Models

### 👤 User Model
```javascript
{
  userName: String (required, unique),
  email: String (required, unique),
  password: String (required, hashed),
  role: String (default: "user")
}
```

### 🛍️ Product Model
```javascript
{
  image: String,
  title: String,
  description: String,
  category: String,
  brand: String,
  price: Number,
  salePrice: Number,
  totalStock: Number,
  averageReview: Number,
  timestamps: true
}
```

### 🛒 Cart Model
```javascript
{
  userId: ObjectId (ref: User),
  items: [{
    productId: ObjectId (ref: Product),
    quantity: Number (min: 1)
  }],
  timestamps: true
}
```

### 📦 Order Model
```javascript
{
  userId: String,
  cartId: String,
  cartItems: [{
    productId: String,
    title: String,
    image: String,
    price: String,
    quantity: Number
  }],
  addressInfo: {
    addressId: String,
    address: String,
    city: String,
    pincode: String,
    phone: String,
    notes: String
  },
  orderStatus: String,
  paymentMethod: String,
  paymentStatus: String,
  totalAmount: Number,
  orderDate: Date,
  orderUpdateDate: Date,
  paymentId: String,
  payerId: String
}
```

## 🔧 Configuration

### Environment Variables
All configuration is handled through environment variables for security and flexibility:

```env
# Database Configuration
MONGODB_URI=mongodb://localhost:27017/ecommerce

# Security
JWT_SECRET=your_jwt_secret_key
NODE_ENV=development

# External Services
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

PAYPAL_CLIENT_ID=your_paypal_client_id
PAYPAL_CLIENT_SECRET=your_paypal_secret
PAYPAL_MODE=sandbox

# Server
PORT=5000
```

### CORS Configuration
The server is configured to accept requests from:
- Frontend: `http://localhost:5173`
- Methods: GET, POST, DELETE, PUT
- Headers: Content-Type, Authorization, Cache-Control, Expires, Pragma
- Credentials: true (for cookies)

## 🚀 Available Scripts

```bash
# Development
npm run dev          # Start development server with nodemon
npm start           # Start production server

# Database
npm run db:seed     # Seed database with sample data (if available)
npm run db:reset    # Reset database (if available)
```

## 🔒 Security Features

### Authentication
- **JWT Tokens**: Secure, stateless authentication
- **HTTP-Only Cookies**: Prevents XSS attacks
- **Password Hashing**: Bcrypt with salt rounds
- **Token Expiration**: 60-minute token lifetime

### Data Protection
- **Input Validation**: Comprehensive request validation
- **SQL Injection Prevention**: Mongoose ODM protection
- **CORS Configuration**: Controlled cross-origin access
- **Environment Variables**: Sensitive data protection

### API Security
- **Protected Routes**: Middleware-based route protection
- **Role-based Access**: Admin vs. user permissions
- **Request Rate Limiting**: (Can be added with express-rate-limit)
- **Data Sanitization**: Input cleaning and validation

## 🐛 Troubleshooting

### Common Issues

1. **Database Connection Failed**
   ```bash
   # Check MongoDB is running
   mongod --version
   
   # For MongoDB Atlas, verify connection string
   # For local MongoDB, ensure service is running
   ```

2. **JWT Token Errors**
   ```bash
   # Verify JWT_SECRET is set in .env
   # Check token expiration (60 minutes)
   # Ensure cookies are enabled in browser
   ```

3. **CORS Issues**
   ```bash
   # Verify frontend URL in CORS configuration
   # Check if frontend is running on correct port
   # Ensure credentials are enabled
   ```

4. **Cloudinary Upload Failures**
   ```bash
   # Verify Cloudinary credentials in .env
   # Check image file size limits
   # Ensure proper file format
   ```

### Debug Mode
Enable debug logging by setting:
```env
NODE_ENV=development
DEBUG=app:*
```

## 📈 Performance Optimization

### Database Optimization
- **Indexing**: Proper database indexes for queries
- **Connection Pooling**: Efficient database connections
- **Query Optimization**: Efficient MongoDB queries

### API Optimization
- **Response Compression**: (Can be added with compression middleware)
- **Caching**: (Can be implemented with Redis)
- **Rate Limiting**: (Can be added for API protection)

## 🚀 Deployment

### Production Checklist
- [ ] Set `NODE_ENV=production`
- [ ] Use strong JWT secret
- [ ] Configure production MongoDB
- [ ] Set up Cloudinary production account
- [ ] Configure PayPal live mode
- [ ] Set up proper CORS for production domain
- [ ] Enable HTTPS
- [ ] Set up monitoring and logging

### Environment Variables for Production
```env
NODE_ENV=production
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/ecommerce
JWT_SECRET=super_secure_production_secret
CLOUDINARY_CLOUD_NAME=production_cloud
PAYPAL_MODE=live
PORT=5000
```

## 🤝 Contributing

We welcome contributions! Here's how you can help:

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Commit your changes**: `git commit -m 'Add amazing feature'`
4. **Push to the branch**: `git push origin feature/amazing-feature`
5. **Open a Pull Request**

### Development Guidelines
- Follow existing code style
- Add proper error handling
- Include input validation
- Write clear comments
- Test your changes thoroughly

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

If you encounter any issues:

1. **Check the logs** for error messages
2. **Verify environment variables** are set correctly
3. **Ensure MongoDB is running** and accessible
4. **Check external service credentials** (Cloudinary, PayPal)
5. **Create an issue** with detailed information

---

**Built with ❤️ using Node.js, Express, and MongoDB**

*Happy coding! 🚀*
