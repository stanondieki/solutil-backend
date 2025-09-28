# Azure Deployment Guide for Solutil Backend

## 📋 Overview

This guide walks you through deploying the Solutil Backend API to Azure App Service for production use.

## 🚀 Quick Deploy Steps

### 1. Create GitHub Repository

1. Go to GitHub and create a new repository named `solutil-backend`
2. Add this backend code to the new repository:

```bash
# From the solutil-backend directory
git remote add origin https://github.com/stanondieki/solutil-backend.git
git branch -M main
git push -u origin main
```

### 2. Create Azure App Service

#### Option A: Azure Portal (GUI)
1. Go to [Azure Portal](https://portal.azure.com)
2. Create Resource → Web App
3. Configure:
   - **Resource Group**: Create new or use existing
   - **Name**: `solutil-backend` (must be globally unique)
   - **Runtime**: Node.js 18 LTS
   - **Region**: Choose closest to your users
   - **Pricing**: B1 Basic ($13.14/month)

#### Option B: Azure CLI
```bash
# Create resource group
az group create --name solutil-rg --location "East US"

# Create App Service plan
az appservice plan create --name solutil-plan --resource-group solutil-rg --sku B1 --is-linux

# Create web app
az webapp create --resource-group solutil-rg --plan solutil-plan --name solutil-backend --runtime "NODE|18-lts"
```

### 3. Configure Environment Variables

In Azure Portal → App Service → Configuration → Application Settings, add:

```
NODE_ENV=production
PORT=8000
MONGODB_URI=mongodb+srv://stanondieki:st12345@cluster0.ukxvw.mongodb.net/solutil?retryWrites=true&w=majority&appName=Cluster0
JWT_SECRET=your-super-secret-jwt-key-here-change-this
JWT_EXPIRES_IN=7d
EMAIL_FROM=infosolu31@gmail.com
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=infosolu31@gmail.com
EMAIL_PASS=your-gmail-app-password
CLOUDINARY_CLOUD_NAME=do3zwtic7
CLOUDINARY_API_KEY=615334634565811
CLOUDINARY_API_SECRET=your-cloudinary-api-secret
CLIENT_URL=https://your-frontend-domain.vercel.app
FRONTEND_URL=https://your-frontend-domain.vercel.app
```

### 4. Deploy from GitHub

1. In Azure Portal → App Service → Deployment → Deployment Center
2. Choose **GitHub** as source
3. Authorize Azure to access your GitHub
4. Select your `solutil-backend` repository
5. Choose **main** branch
6. Click **Save**

Azure will automatically:
- Pull code from GitHub
- Run `npm install`
- Start the application
- Redeploy when you push changes

### 5. Update Frontend Configuration

Update your frontend to use the Azure backend URL:

```javascript
// In your frontend environment variables
NEXT_PUBLIC_API_URL=https://solutil-backend.azurewebsites.net
```

## 🔧 Configuration Details

### Custom Domain (Optional)

1. Purchase domain from Azure or external provider
2. In App Service → Custom domains → Add custom domain
3. Configure DNS records
4. Enable SSL certificate

### SSL Certificate

Azure provides free SSL certificates for `*.azurewebsites.net` domains.
For custom domains, you can get free SSL through Azure.

### Scaling (If Needed)

- **Scale Up**: Increase CPU/RAM (B1 → B2 → B3, etc.)
- **Scale Out**: Add more instances (1 → 2 → 3, etc.)

## 📊 Cost Breakdown

| Service | Plan | Monthly Cost |
|---------|------|-------------|
| Azure App Service | B1 Basic | $13.14 |
| MongoDB Atlas | M0 Free | $0.00 |
| Cloudinary | Free Tier | $0.00 |
| **Total** | | **$13.14** |

## 🔍 Monitoring & Troubleshooting

### Health Check
Your API will be available at:
```
https://solutil-backend.azurewebsites.net/api/health
```

### View Logs
```bash
# Stream logs in real-time
az webapp log tail --name solutil-backend --resource-group solutil-rg

# Download logs
az webapp log download --name solutil-backend --resource-group solutil-rg
```

### Common Issues

1. **App won't start**: Check environment variables are set correctly
2. **Database connection fails**: Verify MongoDB URI and whitelist Azure IPs
3. **CORS errors**: Ensure CLIENT_URL matches your frontend domain
4. **Email not working**: Verify Gmail app password is correct

## 🔄 CI/CD Pipeline

Your deployment is now automated:
- Push to `main` branch → Azure automatically deploys
- No manual deployment needed
- Zero-downtime deployments

## 🛡️ Security Checklist

- [ ] JWT_SECRET is secure and unique
- [ ] Database connection uses SSL
- [ ] Environment variables are properly set
- [ ] CORS is configured for your frontend domain only
- [ ] Rate limiting is enabled
- [ ] Input validation is working

## 📞 Support

If you encounter issues:
1. Check Azure Portal logs
2. Verify environment variables
3. Test endpoints with Postman
4. Check MongoDB Atlas network access

Your backend will be live at:
**https://solutil-backend.azurewebsites.net**