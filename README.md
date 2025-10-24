# 🛍️ MERN E-commerce Platform

A modern, full-stack e-commerce solution built with the MERN stack (MongoDB, Express.js, React, Node.js). This platform provides a complete online shopping experience with both customer and admin interfaces, featuring secure authentication, payment processing, and comprehensive product management.

## ✨ Features

### 🛒 **Customer Features**
- **Browse & Shop**: Beautiful product catalog with advanced filtering and search
- **Smart Shopping Cart**: Add, remove, and manage items with real-time updates
- **Secure Checkout**: Multiple payment options including PayPal integration
- **Order Tracking**: Real-time order status updates and history
- **User Reviews**: Rate and review products to help other customers
- **Address Management**: Save multiple shipping addresses for convenience
- **Responsive Design**: Seamless experience across all devices

### 👨‍💼 **Admin Features**
- **Product Management**: Add, edit, and manage your entire product catalog
- **Order Management**: Track and update order statuses
- **Dashboard Analytics**: Monitor sales and performance metrics
- **Content Management**: Upload and manage homepage banners
- **User Management**: Oversee customer accounts and roles

### 🔐 **Security & Performance**
- **JWT Authentication**: Secure user sessions with HTTP-only cookies
- **Role-based Access**: Separate interfaces for customers and administrators
- **Password Security**: Bcrypt hashing for all user passwords
- **Input Validation**: Comprehensive data validation and sanitization
- **CORS Protection**: Secure cross-origin resource sharing

## 🚀 Quick Start

### Prerequisites
- Node.js (v16 or higher)
- MongoDB (local or cloud instance)
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd mern-ecommerce-2024-master/mern-ecommerce-master
   ```

2. **Install server dependencies**
   ```bash
   cd server
   npm install
   ```

3. **Install client dependencies**
   ```bash
   cd ../client
   npm install
   ```

4. **Environment Setup**
   Create a `.env` file in the server directory:
   ```env
   MONGODB_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret_key
   CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
   CLOUDINARY_API_KEY=your_cloudinary_api_key
   CLOUDINARY_API_SECRET=your_cloudinary_api_secret
   PAYPAL_CLIENT_ID=your_paypal_client_id
   PAYPAL_CLIENT_SECRET=your_paypal_client_secret
   ```

5. **Start the development servers**
   
   **Terminal 1 - Backend Server:**
   ```bash
   cd server
   npm run dev
   ```
   
   **Terminal 2 - Frontend Client:**
   ```bash
   cd client
   npm run dev
   ```

6. **Access the application**
   - **Customer Interface**: http://localhost:5173/shop/home
   - **Admin Interface**: http://localhost:5173/admin/dashboard
   - **API Endpoints**: http://localhost:5000/api

## 📁 Project Structure

```
mern-ecommerce-master/
├── 📁 client/                 # React frontend application
│   ├── 📁 src/
│   │   ├── 📁 components/     # Reusable UI components
│   │   │   ├── 📁 admin-view/    # Admin-specific components
│   │   │   ├── 📁 shopping-view/ # Customer-facing components
│   │   │   ├── 📁 auth/          # Authentication components
│   │   │   ├── 📁 common/        # Shared components
│   │   │   └── 📁 ui/            # Base UI components
│   │   ├── 📁 pages/          # Route components
│   │   ├── 📁 store/          # Redux state management
│   │   └── 📁 assets/         # Images and static files
│   └── 📄 package.json
├── 📁 server/                 # Node.js backend application
│   ├── 📁 controllers/        # Business logic
│   ├── 📁 models/            # MongoDB schemas
│   ├── 📁 routes/            # API endpoints
│   ├── 📁 helpers/           # Utility functions
│   └── 📄 server.js
└── 📄 README.md
```

## 🛠️ Technology Stack

### Frontend
- **React 18** - Modern UI library with hooks
- **Vite** - Lightning-fast build tool and dev server
- **Redux Toolkit** - Predictable state management
- **React Router** - Client-side routing
- **Tailwind CSS** - Utility-first CSS framework
- **Radix UI** - Accessible component primitives
- **Axios** - HTTP client for API calls

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web application framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling
- **JWT** - JSON Web Tokens for authentication
- **Bcrypt** - Password hashing
- **Cloudinary** - Image storage and optimization
- **PayPal SDK** - Payment processing

## 🔌 API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout

### Products
- `GET /api/shop/products` - Get all products
- `GET /api/shop/products/:id` - Get product details
- `POST /api/admin/products` - Create product (Admin)
- `PUT /api/admin/products/:id` - Update product (Admin)
- `DELETE /api/admin/products/:id` - Delete product (Admin)

### Cart & Orders
- `GET /api/shop/cart` - Get user cart
- `POST /api/shop/cart` - Add to cart
- `PUT /api/shop/cart` - Update cart item
- `DELETE /api/shop/cart` - Remove from cart
- `POST /api/shop/order` - Create order
- `GET /api/shop/order` - Get user orders

## 🎨 UI/UX Highlights

- **Modern Design**: Clean, intuitive interface with smooth animations
- **Mobile-First**: Responsive design that works on all screen sizes
- **Accessibility**: WCAG compliant components with keyboard navigation
- **Performance**: Optimized images and lazy loading for fast page loads
- **User Experience**: Intuitive navigation with clear visual feedback

## 🚀 Deployment

### Frontend (Vercel/Netlify)
```bash
cd client
npm run build
# Deploy the 'dist' folder
```

### Backend (Heroku/Railway/DigitalOcean)
```bash
cd server
# Ensure all environment variables are set
npm start
```

## 🤝 Contributing

We welcome contributions! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

If you encounter any issues or have questions, please:
1. Check the [Issues](https://github.com/your-repo/issues) page
2. Create a new issue with detailed information
3. Contact the development team

## 🙏 Acknowledgments

- Built with ❤️ using modern web technologies
- Special thanks to the open-source community
- Inspired by real-world e-commerce needs

---

**Happy Shopping! 🛍️**
