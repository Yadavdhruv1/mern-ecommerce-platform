# 🚀 Deployment Guide - MERN E-commerce Platform

This guide will help you deploy your MERN e-commerce application to production.

## 📋 Prerequisites

Before deploying, you'll need accounts for:
- **Railway** (for backend) - [railway.app](https://railway.app)
- **Vercel** (for frontend) - [vercel.com](https://vercel.com)
- **MongoDB Atlas** (for database) - [mongodb.com/atlas](https://mongodb.com/atlas)
- **Cloudinary** (for images) - [cloudinary.com](https://cloudinary.com)

## 🔧 Step 1: Database Setup (MongoDB Atlas)

1. **Create MongoDB Atlas Account**
   - Go to [mongodb.com/atlas](https://mongodb.com/atlas)
   - Sign up for a free account
   - Create a new cluster

2. **Get Connection String**
   - Click "Connect" on your cluster
   - Choose "Connect your application"
   - Copy the connection string
   - Replace `<password>` with your database password

## 🖼️ Step 2: Image Storage Setup (Cloudinary)

1. **Create Cloudinary Account**
   - Go to [cloudinary.com](https://cloudinary.com)
   - Sign up for a free account

2. **Get API Credentials**
   - Go to Dashboard
   - Copy your Cloud Name, API Key, and API Secret

## 🚀 Step 3: Deploy Backend (Railway)

### Option A: Deploy via Railway Dashboard

1. **Connect to Railway**
   - Go to [railway.app](https://railway.app)
   - Sign up with GitHub
   - Click "New Project"
   - Choose "Deploy from GitHub repo"

2. **Configure Environment Variables**
   ```
   MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/ecommerce
   JWT_SECRET=your_super_secure_jwt_secret_key_here
   CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
   CLOUDINARY_API_KEY=your_cloudinary_api_key
   CLOUDINARY_API_SECRET=your_cloudinary_api_secret
   PAYPAL_CLIENT_ID=your_paypal_client_id
   PAYPAL_CLIENT_SECRET=your_paypal_client_secret
   PAYPAL_MODE=sandbox
   NODE_ENV=production
   PORT=5000
   ```

3. **Deploy**
   - Select your repository
   - Choose the `server` folder as root directory
   - Railway will automatically deploy

### Option B: Deploy via Railway CLI

```bash
# Install Railway CLI
npm install -g @railway/cli

# Login to Railway
railway login

# Initialize project
railway init

# Set environment variables
railway variables set MONGODB_URI="your_mongodb_connection_string"
railway variables set JWT_SECRET="your_jwt_secret"
railway variables set CLOUDINARY_CLOUD_NAME="your_cloudinary_cloud_name"
railway variables set CLOUDINARY_API_KEY="your_cloudinary_api_key"
railway variables set CLOUDINARY_API_SECRET="your_cloudinary_api_secret"
railway variables set PAYPAL_CLIENT_ID="your_paypal_client_id"
railway variables set PAYPAL_CLIENT_SECRET="your_paypal_client_secret"
railway variables set PAYPAL_MODE="sandbox"
railway variables set NODE_ENV="production"

# Deploy
railway up
```

## 🌐 Step 4: Deploy Frontend (Vercel)

### Option A: Deploy via Vercel Dashboard

1. **Connect to Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Sign up with GitHub
   - Click "New Project"
   - Import your repository

2. **Configure Build Settings**
   - Root Directory: `client`
   - Build Command: `npm run build`
   - Output Directory: `dist`

3. **Set Environment Variables**
   ```
   VITE_API_BASE_URL=https://your-railway-backend-url.railway.app/api
   ```

4. **Deploy**
   - Click "Deploy"
   - Vercel will automatically build and deploy

### Option B: Deploy via Vercel CLI

```bash
# Install Vercel CLI
npm install -g vercel

# Login to Vercel
vercel login

# Navigate to client directory
cd client

# Deploy
vercel

# Set environment variables
vercel env add VITE_API_BASE_URL
# Enter: https://your-railway-backend-url.railway.app/api
```

## 🔄 Step 5: Update CORS Configuration

After getting your frontend URL from Vercel, update your Railway backend:

1. **Go to Railway Dashboard**
2. **Navigate to your backend service**
3. **Go to Variables tab**
4. **Add/Update:**
   ```
   FRONTEND_URL=https://your-vercel-frontend-url.vercel.app
   ```

## 🧪 Step 6: Test Your Deployment

1. **Test Backend API**
   ```bash
   curl https://your-railway-backend-url.railway.app/api/auth/register
   ```

2. **Test Frontend**
   - Visit your Vercel URL
   - Try registering a new user
   - Test product browsing
   - Test cart functionality

## 🔧 Troubleshooting

### Common Issues:

1. **CORS Errors**
   - Ensure FRONTEND_URL is set correctly in Railway
   - Check that the frontend URL matches exactly

2. **Database Connection Issues**
   - Verify MongoDB Atlas connection string
   - Check IP whitelist in MongoDB Atlas
   - Ensure database user has proper permissions

3. **Image Upload Issues**
   - Verify Cloudinary credentials
   - Check file size limits
   - Ensure proper file formats

4. **Build Failures**
   - Check build logs in Railway/Vercel
   - Ensure all dependencies are in package.json
   - Verify Node.js version compatibility

## 📊 Monitoring

### Railway Monitoring
- View logs in Railway dashboard
- Monitor resource usage
- Check deployment status

### Vercel Monitoring
- View build logs
- Monitor performance
- Check function invocations

## 🔒 Security Checklist

- [ ] Use strong JWT secrets
- [ ] Enable HTTPS (automatic with Railway/Vercel)
- [ ] Set up proper CORS
- [ ] Use environment variables for secrets
- [ ] Enable MongoDB Atlas security features
- [ ] Set up Cloudinary security settings

## 🎉 Success!

Once deployed, you'll have:
- **Backend API**: `https://your-app.railway.app`
- **Frontend**: `https://your-app.vercel.app`
- **Database**: MongoDB Atlas cluster
- **Images**: Cloudinary storage

Your MERN e-commerce platform is now live! 🚀
