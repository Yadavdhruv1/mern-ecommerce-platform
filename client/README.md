# 🛍️ E-commerce Frontend - React Client

Welcome to the frontend of our modern MERN e-commerce platform! This React application provides a beautiful, responsive shopping experience with both customer and admin interfaces.

## ✨ What You'll Find Here

This isn't just another React app - it's a **complete e-commerce solution** that includes:

### 🛒 **Customer Shopping Experience**
- **Beautiful Homepage**: Eye-catching banners and featured products
- **Smart Product Catalog**: Browse by categories, brands, and filters
- **Advanced Search**: Find exactly what you're looking for
- **Shopping Cart**: Add items, manage quantities, and proceed to checkout
- **Product Reviews**: Read and write reviews to help other shoppers
- **Order Tracking**: Monitor your orders from placement to delivery
- **User Account**: Manage your profile and shipping addresses

### 👨‍💼 **Admin Dashboard**
- **Product Management**: Add, edit, and organize your entire inventory
- **Order Management**: Track and update customer orders
- **Content Management**: Upload and manage homepage banners
- **Analytics Dashboard**: Monitor sales and performance metrics

## 🚀 Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn package manager
- Backend server running (see server README)

### Installation

1. **Navigate to the client directory**
   ```bash
   cd client
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

4. **Open your browser**
   Visit `http://localhost:5173` to see the application

## 🎨 Technology Stack

### Core Technologies
- **React 18** - The latest React with concurrent features
- **Vite** - Lightning-fast build tool and dev server
- **TypeScript Ready** - Full TypeScript support available

### State Management
- **Redux Toolkit** - Modern Redux with less boilerplate
- **React Redux** - Official React bindings for Redux

### UI & Styling
- **Tailwind CSS** - Utility-first CSS framework
- **Radix UI** - Accessible, unstyled UI components
- **Lucide React** - Beautiful, customizable icons
- **Custom Components** - Reusable, themed components

### Routing & Navigation
- **React Router v6** - Declarative routing for React
- **Protected Routes** - Secure access to admin and user areas

### Development Tools
- **ESLint** - Code linting and formatting
- **PostCSS** - CSS processing and optimization
- **Autoprefixer** - Automatic vendor prefixing

## 📁 Project Structure

```
client/
├── 📁 src/
│   ├── 📁 components/          # Reusable UI components
│   │   ├── 📁 admin-view/      # Admin-specific components
│   │   │   ├── header.jsx      # Admin navigation
│   │   │   ├── sidebar.jsx     # Admin sidebar menu
│   │   │   ├── layout.jsx      # Admin page layout
│   │   │   ├── orders.jsx      # Order management
│   │   │   └── product-tile.jsx # Product display
│   │   ├── 📁 shopping-view/   # Customer-facing components
│   │   │   ├── header.jsx      # Customer navigation
│   │   │   ├── layout.jsx      # Customer page layout
│   │   │   ├── product-tile.jsx # Product cards
│   │   │   ├── cart-wrapper.jsx # Shopping cart
│   │   │   └── checkout.jsx    # Checkout process
│   │   ├── 📁 auth/            # Authentication components
│   │   ├── 📁 common/          # Shared components
│   │   └── 📁 ui/              # Base UI components
│   ├── 📁 pages/               # Route components
│   │   ├── 📁 admin-view/      # Admin pages
│   │   ├── 📁 shopping-view/    # Customer pages
│   │   └── 📁 auth/            # Authentication pages
│   ├── 📁 store/               # Redux state management
│   │   ├── 📁 admin/            # Admin state slices
│   │   ├── 📁 shop/             # Shopping state slices
│   │   └── store.js             # Redux store configuration
│   ├── 📁 assets/              # Images and static files
│   └── 📁 lib/                 # Utility functions
├── 📄 package.json            # Dependencies and scripts
├── 📄 vite.config.js          # Vite configuration
├── 📄 tailwind.config.js      # Tailwind CSS configuration
└── 📄 components.json         # UI components configuration
```

## 🎯 Key Features

### 🛡️ **Authentication & Security**
- JWT-based authentication with HTTP-only cookies
- Role-based access control (Customer/Admin)
- Protected routes and middleware
- Secure password handling

### 🛒 **Shopping Experience**
- Product catalog with advanced filtering
- Real-time search functionality
- Shopping cart with persistent storage
- Secure checkout process
- Order history and tracking
- Product reviews and ratings

### 👨‍💼 **Admin Features**
- Complete product management (CRUD)
- Order management and status updates
- User management and analytics
- Content management for banners
- Dashboard with key metrics

### 📱 **Responsive Design**
- Mobile-first approach
- Tablet and desktop optimized
- Touch-friendly interactions
- Fast loading and smooth animations

## 🚀 Available Scripts

```bash
# Development
npm run dev          # Start development server
npm run build        # Build for production
npm run preview      # Preview production build
npm run lint         # Run ESLint

# Production
npm run build        # Create optimized build
```

## 🎨 Customization

### Theming
The app uses Tailwind CSS with a custom theme. You can customize:
- Colors in `tailwind.config.js`
- Component styles in individual component files
- Global styles in `src/index.css`

### Adding New Features
1. Create components in appropriate directories
2. Add routes in `App.jsx`
3. Create Redux slices for state management
4. Add API calls in controllers

## 🔧 Configuration

### Environment Variables
Create a `.env.local` file for local development:
```env
VITE_API_BASE_URL=http://localhost:5000/api
VITE_APP_NAME=E-commerce Platform
```

### Vite Configuration
The `vite.config.js` includes:
- React plugin for JSX support
- Path aliases for clean imports
- Development server configuration

## 🐛 Troubleshooting

### Common Issues
1. **Port already in use**: Change the port in `vite.config.js`
2. **API connection issues**: Ensure backend server is running
3. **Build errors**: Clear node_modules and reinstall dependencies

### Getting Help
- Check the console for error messages
- Ensure all dependencies are installed
- Verify backend server is running on port 5000

## 🤝 Contributing

We welcome contributions! Here's how you can help:

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Commit your changes**: `git commit -m 'Add amazing feature'`
4. **Push to the branch**: `git push origin feature/amazing-feature`
5. **Open a Pull Request**

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**Built with ❤️ using React, Vite, and modern web technologies**


