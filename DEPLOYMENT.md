# 🚀 Deployment Guide - Render.com

This guide will walk you through deploying your AKCENT Dashboard to Render.com with a Neon PostgreSQL database.

## 📋 Prerequisites

- [ ] GitHub account
- [ ] Render.com account (free tier available)
- [ ] Neon.tech account (free tier available)

## Step 1: Create a Neon Database (FREE)

1. **Go to [neon.tech](https://neon.tech)** and sign up (no credit card required)

2. **Create a new project**:
   - Click **"Create Project"**
   - Name: `akcent-dashboard` (or any name)
   - Region: Choose closest to your users (e.g., EU Central, US East)
   - Click **"Create Project"**

3. **Get your connection string**:
   - After creation, click the **"Connect"** button
   - Select **"Pooled connection"** from the dropdown
   - Copy the entire connection string:
   ```
   postgresql://neondb_owner:your_password@ep-xxx-xxx.region.aws.neon.tech/neondb?sslmode=require
   ```
   - **Save this** - you'll need it for Render!

## Step 2: Push to GitHub

1. **Initialize git** (if not already done):
   ```bash
   git init
   git add .
   git commit -m "Initial commit - AKCENT Dashboard"
   ```

2. **Create a new repository on GitHub**:
   - Go to [github.com/new](https://github.com/new)
   - Repository name: `akcent-dashboard`
   - Choose Public or Private
   - **Do NOT** initialize with README (we already have one)
   - Click **"Create repository"**

3. **Push your code**:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/akcent-dashboard.git
   git branch -M main
   git push -u origin main
   ```

## Step 3: Deploy to Render

### 3.1 Create Web Service

1. **Go to [render.com](https://render.com)** and sign in

2. **Click "New +"** → **"Web Service"**

3. **Connect your repository**:
   - Click **"Connect account"** to link GitHub
   - Find and select `akcent-dashboard`
   - Click **"Connect"**

### 3.2 Configure Service Settings

Fill in these details:

| Setting | Value |
|---------|-------|
| **Name** | `akcent-dashboard` (or your choice) |
| **Region** | Choose closest to your database region |
| **Branch** | `main` |
| **Runtime** | `Node` |
| **Build Command** | `npm install && npm run build` |
| **Start Command** | `npm start` |

### 3.3 Add Environment Variables

Scroll down to **"Environment Variables"** section.

Click **"Add Environment Variable"** and add these **THREE** variables:

#### Variable 1: DATABASE_URL
- **Key**: `DATABASE_URL`
- **Value**: Your Neon connection string from Step 1
  ```
  postgresql://neondb_owner:your_password@ep-xxx.neon.tech/neondb?sslmode=require
  ```

#### Variable 2: NODE_ENV
- **Key**: `NODE_ENV`
- **Value**: `production`

#### Variable 3: SESSION_SECRET
- **Key**: `SESSION_SECRET`
- **Value**: Generate a random string (e.g., `my-super-secret-key-12345-change-this`)
  
  💡 **Tip**: Generate a secure secret:
  ```bash
  node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
  ```

### 3.4 Select Plan

- Choose **"Free"** plan
- Click **"Create Web Service"**

### 3.5 Wait for Deployment

Render will now:
- Clone your repository
- Install dependencies
- Build your application
- Start the server

This takes about **2-3 minutes**.

## Step 4: Initialize Database

After deployment completes successfully:

1. **Go to your service** on Render dashboard

2. **Click "Shell"** in the left sidebar

3. **Run this command** to create database tables:
   ```bash
   npm run db:push
   ```

4. **Wait for it to complete** - you should see:
   ```
   ✓ Changes applied
   ```

## 🎉 You're Live!

Your app is now deployed at:
```
https://akcent-dashboard.onrender.com
```
(or whatever name you chose)

### First Login

Use these default credentials:
- **Username**: `Akcent.559`
- **Password**: `Akcent`

⚠️ **IMPORTANT**: Change the password immediately after first login!

## 🔧 Post-Deployment

### Update Your App

Whenever you make changes:

1. **Commit and push to GitHub**:
   ```bash
   git add .
   git commit -m "Description of changes"
   git push
   ```

2. **Render automatically redeploys** your app!

### Custom Domain (Optional)

1. Go to your service on Render
2. Click **"Settings"** → **"Custom Domain"**
3. Add your domain and follow DNS instructions

## ⚠️ Important Notes

### Free Tier Limitations

- **Sleep after 15 minutes** of inactivity
- First request after sleep takes ~30 seconds
- **750 hours/month** of runtime (enough for most use cases)

### Database Backup

Your Neon database:
- ✅ **Always running** (doesn't sleep)
- ✅ **Automatic backups** (free tier: 24 hours retention)
- ✅ **0.5 GB storage** on free tier

### Security Reminders

- ✅ Never commit `.env` files
- ✅ Change default admin password
- ✅ Use strong SESSION_SECRET
- ✅ Regularly update dependencies

## 🐛 Troubleshooting

### Build Fails

**Error**: "Module not found"
- **Solution**: Make sure all dependencies are in `package.json`
- Run `npm install` locally to verify

### Database Connection Error

**Error**: "No database connection string"
- **Solution**: Check that `DATABASE_URL` is set in Environment Variables
- Make sure it's the **pooled connection** string from Neon

### App Won't Start

**Error**: "Port already in use"
- **Solution**: The app automatically uses `process.env.PORT` - no changes needed

### Tables Don't Exist

**Error**: "relation 'users' does not exist"
- **Solution**: Run `npm run db:push` in the Render Shell

## 📊 Monitoring

### View Logs

- Go to your service on Render
- Click **"Logs"** tab
- Monitor real-time application logs

### Check Metrics

- Click **"Metrics"** tab
- View CPU, Memory, and Request metrics

## 🆙 Upgrade to Paid Plan

If you need:
- ⚡ No sleep time
- 🚀 Better performance
- 📈 More resources

Upgrade to Render's **Starter Plan** ($7/month)

---

## Need Help?

- 📧 Render Support: [render.com/support](https://render.com/support)
- 💬 Neon Docs: [neon.tech/docs](https://neon.tech/docs)
- 🐛 GitHub Issues: Open an issue in your repository

---

**Congratulations! Your app is now live! 🎉**
