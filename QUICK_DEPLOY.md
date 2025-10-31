# ⚡ Quick Deploy Checklist

Use this checklist to deploy your app in under 10 minutes!

## ✅ Pre-Deployment Checklist

- [ ] Code is working locally
- [ ] Database schema is up to date
- [ ] Environment variables are documented
- [ ] .gitignore is configured
- [ ] README.md is updated

## 🚀 Deployment Steps

### 1️⃣ Create Neon Database (2 minutes)

1. Go to https://neon.tech → Sign up (FREE)
2. Click "Create Project"
3. Click "Connect" → Select "Pooled connection"
4. Copy connection string:
   ```
   postgresql://neondb_owner:password@ep-xxx.neon.tech/neondb?sslmode=require
   ```

### 2️⃣ Push to GitHub (2 minutes)

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/akcent-dashboard.git
git push -u origin main
```

### 3️⃣ Deploy to Render (5 minutes)

1. Go to https://render.com → Sign in
2. Click "New +" → "Web Service"
3. Connect GitHub repository
4. Configure:
   - **Build Command**: `npm install && npm run build`
   - **Start Command**: `npm start`
5. Add Environment Variables:
   ```
   DATABASE_URL=your_neon_connection_string
   NODE_ENV=production
   SESSION_SECRET=random-secret-key-here
   ```
6. Click "Create Web Service"

### 4️⃣ Initialize Database (1 minute)

1. Wait for deployment to finish
2. Click "Shell" in Render dashboard
3. Run: `npm run db:push`

## 🎉 Done!

Your app is live at: `https://your-app-name.onrender.com`

**Default Login:**
- Username: `Akcent.559`
- Password: `Akcent`

⚠️ **Change password immediately after first login!**

---

## 🔗 Quick Links

- **Neon Dashboard**: https://console.neon.tech
- **Render Dashboard**: https://dashboard.render.com
- **Full Deployment Guide**: See [DEPLOYMENT.md](./DEPLOYMENT.md)

## 💡 Tips

- Free tier sleeps after 15 min (first request takes ~30s)
- Database never sleeps
- Auto-deploys on every git push
- Check logs in Render dashboard if issues occur

---

**Need help?** Check [DEPLOYMENT.md](./DEPLOYMENT.md) for troubleshooting!
